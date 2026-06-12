# Research: sources/llvm-project/lldb/include/lldb/Core/Progress.h

## Purpose
`Progress.h` defines an RAII helper for reporting long-running LLDB work such as debug-info indexing, symbol parsing, and downloads. It guarantees start and completion notifications and throttles high-frequency updates.

## Important APIs/Data Structures
`Progress` stores a unique atomic id, title, details, deterministic or non-deterministic total, optional debugger id, origin, atomic completed count, last-report timestamp, mutex-protected details, and previous completed value. Public APIs are constructor, destructor, `Increment`, `kNonDeterministicTotal`, and `kDefaultHighFrequencyReportTime`.

## Control Flow
Constructing a `Progress` sends an initial update. `Increment` updates completed work and may send an update unless throttled or already complete. Destruction sends a final completed update if one has not already been reported. A missing total is represented internally as `kNonDeterministicTotal`.

## Dependencies
The header depends on `Timeout`, LLDB debugger/user-id types, LLVM `StringMap`, atomics, mutexes, optionals, and strings.

## Integration Points
`DebuggerEvents.h` consumes progress ids/totals through `ProgressEventData`. Long-running module, symbol, and download operations can use this helper to notify debugger UIs and API clients.

## Risks
Progress completion is destructor-driven, so object lifetime directly affects user-visible reporting. Non-deterministic progress ignores `Increment`'s deterministic total semantics. Throttling can suppress intermediate updates.

## Test/Build Signals
Tests should cover start/update/complete sequences, destructor completion, non-deterministic total behavior, debugger-specific reporting, origin tagging, throttling, and concurrent increments.
