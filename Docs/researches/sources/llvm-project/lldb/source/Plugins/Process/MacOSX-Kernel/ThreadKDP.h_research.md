# Research: sources/llvm-project/lldb/source/Plugins/Process/MacOSX-Kernel/ThreadKDP.h

## Purpose
`ThreadKDP.h` declares the LLDB `Thread` subclass used by the KDP remote process plugin.

## Important APIs/data structures
`ThreadKDP` overrides state refresh, name/queue access, register-context creation, and stop-info calculation. It exposes setters for thread name and dispatch queue address plus `SetStopInfoFrom_KDP_EXCEPTION`. State includes thread/queue names, dispatch queue address, and cached stop info.

## Control flow
The process plugin creates one `ThreadKDP` for the kernel thread. LLDB asks the thread for register contexts and stop reasons; KDP async handling updates cached stop info before process state is reported stopped.

## Dependencies
The header depends on LLDB `Process` and `Thread` headers and forward-declares `ProcessKDP`.

## Integration points
`ProcessKDP` is a friend and owns the lifecycle. The implementation creates architecture-specific KDP register contexts and converts KDP exception packets into LLDB stop reasons.

## Risks
Several methods are intentionally simple or stub-like, such as queue name and dump behavior. The thread ID validity rule only rejects zero, matching the synthetic KDP model rather than ordinary user-process thread discovery.

## Test/build signals
Build signals verify `Thread` override compatibility. Runtime signals include successful stop reason calculation and architecture-specific register context creation.
