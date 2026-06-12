# Research: sources/llvm-project/lldb/source/API/SBWatchpoint.cpp

## Purpose

`SBWatchpoint.cpp` implements the public `SBWatchpoint` API wrapper around internal `Watchpoint` objects. It exposes watchpoint identity, state, conditions, hit/ignore counts, description, event extraction, watched type/spec metadata, and read/write mode queries.

## Important APIs and Data Structures

- `SBWatchpoint` stores a weak reference `m_opaque_wp` to an internal `Watchpoint`.
- State APIs include `GetID()`, `IsValid()`, equality operators, `SetEnabled()`, `IsEnabled()`, `Clear()`, `GetSP()`, and `SetSP()`.
- Metadata APIs include `GetWatchAddress()`, `GetWatchSize()`, `GetHardwareIndex()`, `GetType()`, `GetWatchValueKind()`, `GetWatchSpec()`, `IsWatchingReads()`, and `IsWatchingWrites()`.
- Behavior APIs include `GetError()`, `GetHitCount()`, `GetIgnoreCount()`, `SetIgnoreCount()`, `GetCondition()`, `SetCondition()`, and `GetDescription()`.
- Static event helpers include `EventIsWatchpointEvent()`, `GetWatchpointEventTypeFromEvent()`, and `GetWatchpointFromEvent()`.

## Control Flow

Each method locks the weak pointer and returns a safe default when no watchpoint remains. Most state and metadata reads acquire the target API mutex before touching the internal watchpoint. `SetEnabled()` delegates to the process when one exists so installed hardware/software watchpoint state is updated; otherwise it updates the watchpoint object directly. Event helpers unwrap `Watchpoint::WatchpointEventData` from `SBEvent`.

## Dependencies

The implementation depends on `Watchpoint`, `WatchpointList`, `Target`, `Process`, `CompilerType`, public SB wrappers, `Stream`, `ConstString`, and LLDB instrumentation.

## Integration Points

`SBWatchpoint` is returned by `SBValue::Watch()` and target watchpoint APIs. It integrates with process enable/disable flows, target API locking, watchpoint event broadcasting, compiler type wrappers, and command/API presentation through `SBStream`.

## Risks

The weak-pointer storage means an `SBWatchpoint` can become invalid after the target removes the watchpoint. `GetHardwareIndex()` always returns `-1`, so clients must not treat it as an installed hardware slot. `GetWatchSpec()` interns the string to extend C-string lifetime and notes a small intentional leak. Enabling/disabling behavior differs depending on whether a process is live.

## Test/Build Signals

Build signals include API compilation with breakpoint/watchpoint and target headers. Runtime signals include creating watchpoints from values, toggling enabled state with and without a live process, condition and ignore count tests, watchpoint event decoding, description output checks, and read/write/modify mode reporting.
