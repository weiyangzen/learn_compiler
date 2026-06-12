# Research: sources/llvm-project/lldb/unittests/DAP/TestBase.h

## Purpose
This header declares the shared DAP unit-test fixtures, protocol message printers, matchers, and helpers used by DAP tests. It provides the test-facing abstraction over transports, the main loop, mock clients, and debugger/core setup.

## Important APIs/data structures
The header declares gtest `PrintTo` overloads for `Request`, `Response`, `Event`, and `Message`; fixture classes `TransportBase` and `DAPTestBase`; matchers `IsEvent` and `Output`; and members such as `loop`, `log`, `to_client`, `to_server`, `client`, and `dap`.

## Control flow
Tests derive from `TransportBase` when they need DAP transport dispatch only, or from `DAPTestBase` when they need LLDB debugger/core support. Matchers inspect protocol object fields directly, and `Output` builds an expected DAP output event body.

## Dependencies
The header depends on `DAP.h`, `DAPLog.h`, DAP request/response handlers, protocol base definitions, JSON transport test utilities, subsystem RAII, LLDB filesystem/host/main-loop APIs, LLVM JSON/filesystem support, gtest, and gmock.

## Integration points
This header is included by DAP tests for handlers, sessions, variables, and basic transport behavior. It centralizes how DAP messages are displayed in assertion failures and how event expectations are expressed.

## Risks
Because the header exposes fixture internals to many tests, changes in member names or setup semantics can cause broad churn. The `Output` matcher assumes exact JSON object structure and default category `console`.

## Test/build signals
Successful builds indicate fixture declarations match `TestBase.cpp` and protocol type definitions. Failures usually point to changed DAP constructors, protocol fields, gmock matcher types, or LLDB host API dependencies.
