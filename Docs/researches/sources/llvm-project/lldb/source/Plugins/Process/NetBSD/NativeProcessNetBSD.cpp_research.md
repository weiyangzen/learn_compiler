# Research: sources/llvm-project/lldb/source/Plugins/Process/NetBSD/NativeProcessNetBSD.cpp

## Purpose
`NativeProcessNetBSD.cpp` implements LLDB's native NetBSD process backend. It launches or attaches to inferiors, monitors ptrace/waitpid events, manages LWP threads, performs memory and auxv IO, handles fork/vfork events, reports memory maps, and saves core files.

## Important APIs/data structures
Key components include `NativeProcessNetBSD::Manager`, `NativeProcessNetBSD`, `PtraceWrapper`, `StopProcess`, `MonitorSIGTRAP`, `MonitorSignal`, `Resume`, `PopulateMemoryRegionCache`, `ReadMemory`, `WriteMemory`, `SetupTrace`, `ReinitializeThreads`, and `MonitorClone`. Important data includes `m_sigchld_handle`, `m_arch`, `m_main_loop`, `m_supports_mem_region`, `m_threads`, and inherited ELF memory-region cache.

## Control flow
Launch forks through `ProcessLauncherPosixFork`, waits for the exec stop, detects architecture, creates the process, enables ptrace event masks, initializes threads, and marks them SIGSTOP-stopped. Attach retrieves architecture, issues `PT_ATTACH`, waits, sets tracing, initializes threads, and stops. SIGCHLD dispatch decodes wait status and routes stops to SIGSTOP, SIGTRAP, or generic signal handlers. Resume applies per-thread resume/step/suspend requests, optionally sets signal info, then `PT_CONTINUE`s the process.

## Dependencies
The file depends on NetBSD ptrace requests, `waitpid`, `sysctl`, `kinfo_getvmmap`, `uvm` protections, ELF auxv definitions, LLDB `NativeProcessELF`, `NativeThreadNetBSD`, POSIX logging, host process info, and the main loop signal registration API.

## Integration points
It subclasses `NativeProcessELF`, so ELF auxv and SVR4 library logic can be reused. `NativeThreadNetBSD` objects represent LWPs and delegate register access to NetBSD register contexts. The manager advertises multiprocess, fork, vfork, pass-signals, auxv, SVR4 libraries, and savecore extensions.

## Risks
Signal passing is constrained: multiple distinct signals or partial-thread-group signals are rejected. Memory-region support is disabled permanently after `kinfo_getvmmap` failure. Fork/vfork event handling depends on ptrace event masks and child wait ordering. Thread reinitialization clears old thread objects and can drop per-thread state except where explicitly copied.

## Test/build signals
Signals include NetBSD-only compilation, launch/attach smoke tests, SIGTRAP variants for breakpoint/trace/exec/fork/LWP/dbreg, memory read/write via `PT_IO`, auxv read, vmmap lookup, savecore via `PT_DUMPCORE`, and fork/vfork extension behavior.
