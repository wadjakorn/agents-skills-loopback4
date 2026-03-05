# LoopBack 4 Reference Map

This file curates high-signal links from `./ctx7/loopback4.md` and maps them to this repository's current patterns.

## Core API Construction

- [Controllers](https://loopback.io/doc/en/lb4/Controllers)
  - Maps to endpoint work in `src/controllers`, where decorators and request metadata define REST behavior.
- [Repository](https://loopback.io/doc/en/lb4/Repository)
  - Maps to data-access patterns for models, datasources, and repository wiring in LB4.
- [Booting an Application](https://loopback.io/doc/en/lb4/Booting-an-Application)
  - Matches `BootMixin` usage and artifact discovery conventions in `src/application.ts`.
- [Configuring applications](https://loopback.io/doc/en/lb4/Configuring-applications)
  - Relevant for constructor/rest config decisions and application-level bindings.

## Authentication And Authorization

- [Authentication tutorial](https://loopback.io/doc/en/lb4/Authentication-tutorial)
  - Baseline for JWT patterns that complement this repo's auth setup.
- [Authorization overview](https://loopback.io/doc/en/lb4/Authorization-overview)
  - Useful when endpoint permissions go beyond basic authentication.
- [Implement your own strategy](https://loopback.io/doc/en/lb4/Implement-your-own-strategy)
  - Relevant to custom strategy implementation such as API key flows.
- [Authentication component action](https://loopback.io/doc/en/lb4/Authentication-component-action)
  - Useful for sequence-level auth action understanding.

## OpenAPI And REST Behavior

- [Customizing how openapi spec is served](https://loopback.io/doc/en/lb4/Customizing-how-openapi-spec-is-served)
  - Useful when changing explorer/spec output behavior.
- [Validation REST layer](https://loopback.io/doc/en/lb4/Validation-REST-layer)
  - Reference for request validation and schema-driven constraints.
- [REST action sequence](https://loopback.io/doc/en/lb4/REST-action-sequence)
  - Useful when troubleshooting request lifecycle and handler ordering.

## Data Connectors And Storage

- [Database connectors](https://loopback.io/doc/en/lb4/Database-connectors)
  - Connector capabilities overview for backend integration decisions.
- [Connectors reference](https://loopback.io/doc/en/lb4/Connectors-reference)
  - Practical connector option lookup during datasource updates.
- [Connecting to MySQL](https://loopback.io/doc/en/lb4/Connecting-to-MySQL)
  - Matches this repo's MySQL-focused data setup.
- [MySQL connector](https://loopback.io/doc/en/lb4/MySQL-connector)
  - Connector details for tuning and behavior.
- [Redis connector](https://loopback.io/doc/en/lb4/Redis-connector)
  - Relevant to cache/key-value usage and existing Redis bindings.

## Operations, Debugging, And Examples

- [Troubleshooting](https://loopback.io/doc/en/lb4/Troubleshooting)
  - First stop for common runtime and startup issues.
- [Setting debug strings](https://loopback.io/doc/en/lb4/Setting-debug-strings)
  - Useful for targeted LB4 diagnostic logging.
- [Examples](https://loopback.io/doc/en/lb4/Examples)
  - General sample implementations for pattern comparison.
- [Download examples](https://loopback.io/doc/en/lb4/Download-examples)
  - Fast path to runnable reference apps via CLI.
