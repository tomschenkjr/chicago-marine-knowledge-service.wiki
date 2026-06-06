# Chicago Marine Knowledge Service — Architecture Revision

## 1. Naming

The primary service repository will be named:

```text
chicago-marine-knowledge-service
```

The MCP wrapper repository should be named something like:

```text
chicago-marine-knowledge-mcp
```

OpenGrid is no longer the framing application for the service. OpenGrid should be treated as one downstream client of the Chicago Marine Knowledge Service.

---

## 2. Product Boundary

The Chicago Marine Knowledge Service is a reusable marine-weather and sailing-conditions knowledge service for the Chicago lakefront and nearby Lake Michigan waters.

It should provide a generic API that can be consumed by:

```text
OpenGrid
MCP servers
LLM agents
web applications
mobile applications
dashboards
alerting systems
scheduled automations
future civic or recreational boating tools
```

The service should not contain OpenGrid-specific assumptions, UI logic, map-layer logic, or chat-interface logic.

Instead, it should expose structured marine knowledge that downstream applications can use however they want.

---

## 3. Revised Purpose

The Chicago Marine Knowledge Service retrieves, stores, relates, and interprets marine-weather data for Chicago-area sailing and boating conditions.

It combines:

```text
NOAA marine forecasts
real-time sensor observations
marine alerts
forecast zones
shoreline and offshore places
sensor-to-place relationships
place exposure profiles
route and water-area context
sailing condition rules
```

The service should support questions such as:

```text
How are conditions near Foster Beach?
Which sensors are relevant to Monroe Harbor?
Why is Dever Crib being used for this place?
Is the NOAA forecast aligned with current observations?
What are the current open-lake conditions compared with shoreline conditions?
What marine alerts apply to this area?
What should a downstream app tell a sailor about this route?
```

---

## 4. Revised High-Level Architecture

```text
Downstream clients
  - OpenGrid
  - MCP server
  - LLM agents
  - mobile apps
  - web dashboards
  - alerting tools
        ↓
Chicago Marine Knowledge Service API
        ↓
Source connectors
  - NOAA Marine Weather MCP
  - sensor APIs
  - future buoy / harbor / beach APIs
        ↓
Normalization + enrichment layer
        ↓
Postgres/PostGIS + Redis
        ↓
Marine condition engine
        ↓
Structured marine context + optional plain-language summaries
```

The service is the core domain layer.

OpenGrid is simply one client.

The MCP server is another client.

---

## 5. Downstream Client Model

The service should expose general-purpose endpoints and avoid client-specific naming.

Use names like:

```http
POST /v1/marine/conditions
POST /v1/marine/context
GET  /v1/marine/places/{place_id}
GET  /v1/marine/sensors
GET  /v1/marine/sensors/{sensor_id}/latest
GET  /v1/marine/zones/{zone_code}/forecast
GET  /v1/marine/relationships
GET  /v1/marine/alerts
```

Avoid names like:

```http
/v1/opengrid/weather
/v1/weather/chat-context
/v1/weather/map-layers
```

If a downstream app needs a custom response shape, that can be handled by a thin client adapter or optional response profile.

Example:

```json
{
  "response_profile": "compact_llm"
}
```

or:

```json
{
  "response_profile": "map_application"
}
```

But the core service should remain application-neutral.

---

## 6. Revised Repository Split

There will be two repositories.

### Repository 1

```text
chicago-marine-knowledge-service
```

Responsibilities:

```text
REST API
database schema
Postgres/PostGIS relationships
Redis caching
source connectors
NOAA Marine MCP client
sensor API clients
normalization
forecast-vs-observed comparison
marine condition assessments
plain-language summary generation, if enabled
Terraform / AWS deployment
```

### Repository 2

```text
chicago-marine-knowledge-mcp
```

Responsibilities:

```text
MCP tools
MCP resources
MCP prompts
thin wrapper around chicago-marine-knowledge-service
no direct database access
no duplicated condition logic
no direct source API calls unless explicitly needed later
```

---

## 7. Revised Service Description

The Chicago Marine Knowledge Service is a domain API for Chicago-area marine conditions.

It should answer:

```text
What is the forecast?
What is actually happening now?
Which observations are relevant to this place?
How do current observations compare to the forecast?
How fresh and trustworthy are the observations?
What marine alerts apply?
What does this mean for sailing or boating?
```

It should return structured, source-grounded responses that can be used by many clients.

---

## 8. Revised Core Domain Concepts

The service should model:

```text
Place
WaterArea
ForecastZone
Sensor
Observation
Forecast
Alert
ConditionAssessment
SensorPlaceRelevance
ExposureProfile
Route
Agency
ObservableProperty
MeasurementMethod
```

The core graph semantics remain:

```text
Place → within_zone → ForecastZone
Place → part_of → WaterArea
Place → has_exposure_profile → ExposureProfile

Sensor → located_at → Place
Sensor → relevant_to → Place
Sensor → represents → WaterArea / ExposureProfile
Sensor → measures → ObservableProperty
Sensor → produces → Observation

Forecast → applies_to → ForecastZone / WaterArea / Place
Forecast → predicts → ForecastedCondition
Forecast → issued_by → Agency

Observation → produced_by → Sensor
Observation → observed_property → ObservableProperty
Observation → observed_at_place → Place
Observation → observed_at_time → DateTime

ConditionAssessment → derived_from → Forecast
ConditionAssessment → derived_from → Observation
ConditionAssessment → derived_from → Alert
ConditionAssessment → affects → Place / WaterArea / Route
ConditionAssessment → interpreted_as → MarineImpact / SailingImpact

Alert → applies_to → ForecastZone / Place / WaterArea
Alert → issued_by → Agency
```

---

## 9. Revised API Names

### Health

```http
GET /health
```

### Get marine conditions

```http
POST /v1/marine/conditions
```

Purpose:

Return forecast, observations, alerts, relationship context, comparison, and interpreted marine condition for a place, coordinate, water area, or route.

### Get LLM-ready marine context

```http
POST /v1/marine/context
```

Purpose:

Return compact, source-grounded context suitable for an LLM or downstream natural-language interface.

This replaces the earlier OpenGrid-specific `chat-context` naming.

### Get relevant sensors

```http
GET /v1/marine/sensors/relevant
```

### Get latest sensor reading

```http
GET /v1/marine/sensors/{sensor_id}/latest
```

### Get forecast for marine zone

```http
GET /v1/marine/zones/{zone_code}/forecast
```

### Get relationships

```http
GET /v1/marine/relationships
```

### Get alerts

```http
GET /v1/marine/alerts
```

---

## 10. Revised Example Request

```http
POST /v1/marine/conditions
```

```json
{
  "place": {
    "name": "Foster Beach",
    "lat": 41.978,
    "lon": -87.651
  },
  "activity": "sailing",
  "time_window": {
    "start": "now",
    "duration_hours": 4
  },
  "boat_profile": "keelboat",
  "crew_profile": "casual",
  "include_sources": true,
  "include_plain_language": true,
  "response_profile": "default"
}
```

---

## 11. Revised Example Response

```json
{
  "place": {
    "id": "uuid",
    "name": "Foster Beach",
    "type": "beach",
    "exposure_profile": "shoreline",
    "forecast_zone": {
      "code": "LMZ741",
      "name": "Chicago nearshore waters"
    }
  },
  "forecast": {
    "source": "NOAA Marine Weather MCP",
    "summary": "SSE winds 10 to 15 kt",
    "wind_direction": "SSE",
    "wind_speed_min_kt": 10,
    "wind_speed_max_kt": 15,
    "gust_max_kt": null,
    "valid_from": "2026-06-06T12:00:00-05:00",
    "valid_to": "2026-06-06T18:00:00-05:00",
    "issued_at": "2026-06-06T09:30:00-05:00"
  },
  "observations": [
    {
      "sensor": {
        "id": "uuid",
        "name": "Dever Crib",
        "source": "sensor_api",
        "representativeness": "open_lake",
        "relationship_to_place": "same_forecast_zone_offshore_reference",
        "distance_meters": 6800,
        "caveat": "Offshore sensor may overstate shoreline conditions."
      },
      "wind_speed_kt": 19,
      "wind_gust_kt": 23,
      "wind_direction": "SSE",
      "observed_at": "2026-06-06T15:05:00-05:00",
      "freshness_minutes": 5,
      "quality_status": "ok"
    }
  ],
  "alerts": [],
  "comparison": {
    "forecast_alignment": "observed_above_forecast",
    "wind_delta_kt": 4,
    "gust_delta_kt": 8,
    "confidence": "medium_high",
    "notes": [
      "Observed sustained wind exceeds forecast maximum by 4 kt.",
      "Observed gusts exceed forecast maximum by 8 kt."
    ]
  },
  "marine_condition": {
    "status": "sporty",
    "severity": "moderate",
    "impact": "Open-lake winds are stronger than the NOAA zone forecast suggests.",
    "recommendations": [
      "Expect more heel once outside protected water.",
      "Consider reefing depending on boat and crew comfort.",
      "Watch the 30- to 60-minute trend before departure."
    ],
    "caveats": [
      "Dever Crib is offshore and may not perfectly represent shoreline or harbor conditions."
    ]
  },
  "plain_language": "NOAA forecasts SSE winds up to 15 kt for the nearshore zone, but Dever Crib is currently showing 19 kt from the SSE with gusts around 23 kt. Because Dever Crib is an offshore/open-lake sensor in the same forecast zone as Foster Beach, this suggests conditions away from shore are stronger than the forecast implies. Expect a sportier sail once outside protected water.",
  "sources": [
    {
      "type": "forecast",
      "name": "NOAA Marine Weather MCP",
      "retrieved_at": "2026-06-06T15:10:00-05:00"
    },
    {
      "type": "observation",
      "name": "Dever Crib",
      "observed_at": "2026-06-06T15:05:00-05:00"
    }
  ]
}
```

---

## 12. Revised LLM Context Endpoint

```http
POST /v1/marine/context
```

Purpose:

Return compact, source-grounded marine context suitable for any downstream LLM interface.

This endpoint should not assume OpenGrid.

Request:

```json
{
  "message": "How are sailing conditions near Foster Beach?",
  "location_context": {
    "place": "Foster Beach",
    "lat": 41.978,
    "lon": -87.651
  },
  "activity": "sailing"
}
```

Response:

```json
{
  "question": "How are sailing conditions near Foster Beach?",
  "answer_context": {
    "place": "Foster Beach",
    "forecast_zone": "LMZ741",
    "forecast_summary": "SSE winds 10 to 15 kt",
    "observed_summary": "Dever Crib reports SSE winds 19 kt, gusting 23 kt",
    "comparison": "Observed winds are above the forecast range",
    "marine_status": "sporty",
    "caveat": "Dever Crib is offshore/open-lake and may overstate shoreline conditions"
  },
  "llm_instructions": [
    "Use only the provided marine-weather evidence.",
    "Distinguish forecast from observed conditions.",
    "Mention source timestamps when available.",
    "Mention stale sensor data if freshness_minutes is greater than 15.",
    "Use sailing and boating language but avoid absolute safety guarantees."
  ],
  "sources": [
    {
      "type": "forecast",
      "name": "NOAA Marine Weather MCP",
      "retrieved_at": "2026-06-06T15:10:00-05:00"
    },
    {
      "type": "sensor",
      "name": "Dever Crib",
      "observed_at": "2026-06-06T15:05:00-05:00"
    }
  ]
}
```

---

## 13. Revised MCP Server Naming

The MCP repo should be named:

```text
chicago-marine-knowledge-mcp
```

The MCP server should identify itself as:

```text
chicago-marine-knowledge
```

The MCP server is a thin wrapper around the Chicago Marine Knowledge Service.

It should expose tools like:

```text
get_marine_conditions
get_sailing_conditions
get_marine_relationships
get_current_observations
get_marine_forecast
get_marine_context
```

The MCP server should call:

```text
chicago-marine-knowledge-service
```

It should not call the database, NOAA, or sensor APIs directly unless explicitly required later.

---

## 14. Revised MCP Tool Names

### get_marine_conditions

General-purpose tool for marine conditions.

### get_sailing_conditions

Sailing-specific version of marine conditions.

### get_marine_relationships

Explains forecast zone, sensor, place, and exposure relationships.

### get_current_observations

Returns latest observations for a place or sensor.

### get_marine_forecast

Returns forecast for a place, coordinate, or NOAA zone.

### get_marine_context

Returns compact LLM-ready context.

---

## 15. Revised MCP Example

```python
from mcp.server.fastmcp import FastMCP
import httpx
from app.settings import settings

mcp = FastMCP("chicago-marine-knowledge")

@mcp.tool()
async def get_sailing_conditions(
    place: str | None = None,
    lat: float | None = None,
    lon: float | None = None,
    time_window: str = "next_4_hours",
    boat_profile: str = "keelboat",
    crew_profile: str = "casual",
    include_plain_language: bool = True
) -> dict:
    """
    Get sailing-focused marine conditions for a Chicago-area place or coordinate.
    Returns forecast, observations, comparison, alerts, source evidence,
    and sailing interpretation.
    """

    payload = {
        "place": {
            "name": place,
            "lat": lat,
            "lon": lon
        },
        "activity": "sailing",
        "time_window": {
            "start": "now",
            "duration_hours": 4
        },
        "boat_profile": boat_profile,
        "crew_profile": crew_profile,
        "include_sources": True,
        "include_plain_language": include_plain_language
    }

    async with httpx.AsyncClient(timeout=20) as client:
        response = await client.post(
            f"{settings.marine_knowledge_api_base_url}/v1/marine/conditions",
            headers={"Authorization": f"Bearer {settings.marine_knowledge_api_token}"},
            json=payload
        )
        response.raise_for_status()
        return response.json()
```

---

## 16. Revised Environment Variables

For the service repo:

```text
DATABASE_URL
REDIS_URL
NOAA_MCP_URL
SERVICE_API_TOKEN
ENVIRONMENT
LOG_LEVEL
```

For the MCP repo:

```text
MARINE_KNOWLEDGE_API_BASE_URL
MARINE_KNOWLEDGE_API_TOKEN
MCP_SERVER_NAME
LOG_LEVEL
```

Avoid OpenGrid-specific environment variables in either repository.

---

## 17. Revised Codex Prompt for Service Repo

```text
Implement the MVP for the chicago-marine-knowledge-service repository.

Build a generic Chicago-area marine knowledge API using Python FastAPI, PostgreSQL/PostGIS, Redis, SQLAlchemy, Alembic, Pydantic, httpx, pytest, Docker, and Docker Compose.

Do not make this service OpenGrid-specific. OpenGrid is only one downstream consumer.

Implement:
1. Health endpoint.
2. Database models and Alembic migration for Place, ForecastZone, Sensor, PlaceForecastZone, SensorPlaceRelevance, Observation, Forecast, Alert, and ConditionAssessment.
3. POST /v1/marine/conditions.
4. POST /v1/marine/context.
5. GET /v1/marine/relationships.
6. GET /v1/marine/sensors/relevant.
7. GET /v1/marine/sensors/{sensor_id}/latest.
8. GET /v1/marine/zones/{zone_code}/forecast.
9. A mock NOAA Marine MCP connector.
10. A mock sensor API connector.
11. A condition engine that compares forecasted wind against observed wind and assigns marine/sailing categories.
12. Redis cache interface for latest forecasts and observations.
13. Unit tests for condition engine, normalization, and API responses.
14. Dockerfile and Docker Compose.

Keep the implementation modular.
Do not implement the MCP server in this repo.
Avoid OpenGrid-specific names, routes, schemas, or assumptions.
```

---

## 18. Revised Codex Prompt for MCP Repo

```text
Implement the MVP for the chicago-marine-knowledge-mcp repository.

Build a thin Python MCP server that wraps the chicago-marine-knowledge-service REST API.

Implement MCP tools:
1. get_marine_conditions
2. get_sailing_conditions
3. get_marine_relationships
4. get_current_observations
5. get_marine_forecast
6. get_marine_context

The MCP server should:
- Use httpx to call the Chicago Marine Knowledge Service API.
- Use environment variables for MARINE_KNOWLEDGE_API_BASE_URL and MARINE_KNOWLEDGE_API_TOKEN.
- Not connect directly to the database.
- Not call NOAA or sensor APIs directly.
- Not duplicate condition logic.
- Return structured API responses unchanged except for validation or minor formatting.
- Include Dockerfile, README, and basic tests.
- Avoid OpenGrid-specific names, routes, schemas, or assumptions.
```

---

## 19. Revised Design Decision

### Decision: Decouple from OpenGrid

The service will be generic and named `chicago-marine-knowledge-service`.

OpenGrid will be a downstream client, not the organizing frame.

Reason:

```text
The same marine condition intelligence can support many consumers:
OpenGrid, MCP clients, LLM agents, web apps, mobile apps, dashboards, alerting tools, and future boating applications.

Decoupling the service from OpenGrid keeps the domain model cleaner, makes deployment more flexible, and prevents UI-specific assumptions from leaking into the core marine knowledge layer.
```
