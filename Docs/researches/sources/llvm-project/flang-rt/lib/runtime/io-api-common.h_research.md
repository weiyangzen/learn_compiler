# Research: sources/llvm-project/flang-rt/lib/runtime/io-api-common.h

## Purpose
Provides shared inline helpers for public I/O API entry points, mainly around external unit acquisition and list-directed external statement creation.

## Important APIs/Data Structures
Key helpers are `NoopUnit`, `GetOrCreateUnit`, and the template `BeginExternalListIO<DIR, STATE>`. They operate on `Cookie`, `ExternalFileUnit`, `Terminator`, `Direction`, and I/O statement state templates.

## Control Flow
`GetOrCreateUnit` validates unit numbers, creates an `ErroneousIoStatementState` cookie on invalid units, and otherwise retrieves/creates an external unit with correct formatting expectations. `BeginExternalListIO` then begins a direction-specific list-directed statement on that unit.

## Dependencies
Includes `unit.h`, `io-stmt.h`, `terminator.h`, optional support, and public `io-api.h`.

## Integration Points
Included by `io-api.cpp`, `io-api-minimal.cpp`, and other API translation units. It keeps common behavior identical between full and minimal I/O APIs.

## Risks
Because these helpers are inline, changes can affect multiple API builds. Error-cookie construction must remain valid even when a unit cannot be acquired. Unit-number validation must match public API contracts.

## Test/Build Signals
Tests should cover list-directed external input/output, invalid unit numbers, implicit unit creation, and formatting/unformatted conflicts. Build signals include successful inclusion in both full and minimal I/O runtime modes.
