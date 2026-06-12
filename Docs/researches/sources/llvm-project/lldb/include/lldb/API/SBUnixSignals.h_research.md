# Research: sources/llvm-project/lldb/include/lldb/API/SBUnixSignals.h

## Purpose
`SBUnixSignals` exposes the signal table and per-signal debugger policy for a process or platform. It lets clients query names/numbers and control suppress/stop/notify behavior.

## Important APIs/Data Structures
Methods include `Clear`, validity, `GetSignalAsCString`, `GetSignalNumberFromName`, `GetShouldSuppress`, `SetShouldSuppress`, `GetShouldStop`, `SetShouldStop`, `GetShouldNotify`, `SetShouldNotify`, `GetNumSignals`, `GetSignalAtIndex`, and internal `GetSP`/`SetSP`. It wraps `UnixSignalsSP`.

## Control Flow
Clients get signal settings from a process or platform, inspect signal numbers/names, then update debugger policy for selected signals.

## Dependencies
Includes `SBDefines.h`; uses Unix signal shared pointer internals.

## Integration Points
Produced by `SBProcess::GetUnixSignals` and `SBPlatform::GetUnixSignals`, affecting process signal handling behavior.

## Risks
Signal sets vary by OS and platform. Changing suppress/stop/notify policies can alter debugging behavior dramatically.

## Test/Build Signals
Tests should cover common signal mappings, invalid signal names/numbers, policy round-trips, platform-specific signal counts, and effects during process signal delivery.
