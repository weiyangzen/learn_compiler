# Research: sources/llvm-project/lldb/tools/lldb-dap/DAPSessionManager.h

## Purpose
Declares shared session management for lldb-dap processes that can host multiple DAP sessions.

## Important APIs/data structures
Declares `ManagedEventThread` and singleton `DAPSessionManager`. The manager exposes registration, unregistration, active-session enumeration, global disconnect/wait, per-debugger event-thread lookup, target-to-DAP lookup, and expired-thread cleanup.

## Control flow
The public API establishes the lifecycle contract: sessions register with their main loop, disconnect or unregister during shutdown, and acquire a shared event thread keyed by debugger ID.

## Dependencies
Uses LLDB debugger/target/broadcaster types, `MainLoop`, LLVM `Error`, and standard threading containers.

## Integration points
Integrated with `DAP` lifecycle and `EventHelper` dispatch. `FindDAP` is the bridge from LLDB target events back to the owning DAP instance.

## Risks
The singleton intentionally leaks to avoid destructor-order problems. This is acceptable for process lifetime but must be considered by leak tooling. Weak-pointer thread reuse requires careful cleanup.

## Test/build signals
Compilation validates declarations against implementation. Behavioral tests should simulate multiple sessions sharing a debugger and sessions owning different targets.
