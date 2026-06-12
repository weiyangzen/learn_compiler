# Research: sources/llvm-project/lldb/source/API/SBUnixSignals.cpp

## Purpose

`SBUnixSignals.cpp` implements the public wrapper around LLDB's Unix signal policy table. It exposes signal names/numbers and per-signal suppress, stop, and notify behavior.

## Important APIs and Data Structures

- `SBUnixSignals` stores a weak pointer to `UnixSignals` in `m_opaque_wp`.
- Lifecycle APIs include constructors, assignment, `GetSP()`, `SetSP()`, `Clear()`, `IsValid()`, and `operator bool()`.
- Lookup APIs include `GetSignalAsCString()`, `GetSignalNumberFromName()`, `GetNumSignals()`, and `GetSignalAtIndex()`.
- Policy APIs include `GetShouldSuppress()`, `SetShouldSuppress()`, `GetShouldStop()`, `SetShouldStop()`, `GetShouldNotify()`, and `SetShouldNotify()`.

## Control Flow

Every public query locks the weak pointer into a `UnixSignalsSP`. If it is valid, the method forwards to the private signal table; otherwise it returns a neutral value such as `nullptr`, `LLDB_INVALID_SIGNAL_NUMBER`, `false`, or `-1`. Setters return whether the underlying policy update succeeded.

## Dependencies

The file depends on private `UnixSignals`, `Process`, and `Platform` signal facilities, LLDB signal constants, `SBUnixSignals`, shared/weak pointers, and instrumentation.

## Integration Points

Signal policies are associated with platforms and processes and are exposed to API clients that need to inspect or tune debugger behavior for Unix signals. They influence how process stops are suppressed, reported, or delivered as user-visible stop reasons.

## Risks

The weak pointer can expire, so callers must check validity. Signal numbering and names are platform-specific. Changing suppress/stop/notify defaults has direct impact on process-control behavior and user-visible stops.

## Test/Build Signals

Tests should cover platform-specific signal lookup, policy toggling, invalid signal numbers, expired-wrapper behavior, and process stop behavior after policy changes. Build signals include compatibility with `UnixSignals` methods and LLDB signal constants.
