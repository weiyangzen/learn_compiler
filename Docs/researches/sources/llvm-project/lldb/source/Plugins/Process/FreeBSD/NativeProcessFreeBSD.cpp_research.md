# Research: sources/llvm-project/lldb/source/Plugins/Process/FreeBSD/NativeProcessFreeBSD.cpp

## Purpose
Implements LLDB's native FreeBSD process backend, including launch/attach, ptrace event monitoring, thread tracking, resume/stop control, memory maps, memory access, breakpoints, auxv retrieval, trace setup, clone/vfork handling, and core saving.

## Important APIs/data structures
`NativeProcessFreeBSD::Manager`, `CanTrace`, `Launch`, `Attach`, `GetSupportedExtensions`, `MonitorCallback`, `MonitorSIGTRAP`, `PtraceWrapper`, `GetSoftwareBreakpointTrapOpcode`, `Resume`, `Halt`, `Detach`, `Kill`, `GetMemoryRegionInfo`, `PopulateMemoryRegionCache`, `SetBreakpoint`, `SigchldHandler`, `AddThread`, `RemoveThread`, `ReadMemory`, `WriteMemory`, `GetAuxvData`, `SetupTrace`, `ReinitializeThreads`, `MonitorClone`, and `SaveCore`.

## Control flow
Launch/attach check tracing permissions and establish ptrace control, then initialize process state and thread objects. SIGCHLD callbacks decode wait statuses; SIGTRAP events handle breakpoints, watchpoints, single-step, exec, fork/vfork, LWP create/exit, and normal signals. Resume applies per-thread actions and ptrace requests. Memory-region cache reads FreeBSD procstat data; memory access uses ptrace I/O; core saving uses a FreeBSD core-dump request.

## Dependencies
Depends on FreeBSD ptrace requests, wait status macros, procstat memory maps, ELF auxv access, LLDB native process/thread abstractions, software single-step support, architecture breakpoint opcode utilities, and `NativeThreadFreeBSD`.

## Integration points
This is the native process engine for FreeBSD lldb-server and feeds FreeBSD register contexts, thread stop reasons, platform launch/attach, memory-region queries, and core saving.

## Risks
The monitor path is event-dense and must keep thread lists synchronized with ptrace events. Optional kernel features such as memory-region and core-save support require fallback errors. Signal, fork/vfork, and exec events can race with thread refresh if wait statuses are mishandled.

## Test/build signals
FreeBSD native-debugging tests should cover launch/attach, breakpoints, single-step, thread creation/exit, fork/vfork events, memory map queries, auxv reads, and `process save-core`.
