# Research: sources/llvm-project/lldb/tools/debugserver/source/MacOSX/MachTask.mm

## Purpose
Implements task-level Mach operations for debugserver: suspending/resuming the inferior task, reading/writing memory, querying memory/profile data, obtaining task ports, installing and running the Mach exception receiver thread, reading dyld all-image-info addresses, and managing remote allocations.

## Important APIs/data structures
Core methods include `Suspend`, `Resume`, `ReadMemory`, `WriteMemory`, `GetMemoryRegionInfo`, `GetMemoryTags`, `GetProfileData`, `TaskPortForProcessID`, `BasicInfo`, `IsValid`, `StartExceptionThread`, `ShutDownExceptionThread`, `ExceptionThread`, `GetDYLDAllImageInfosAddress`, `AllocateMemory`, `DeallocateMemory`, `ClearAllocations`, and `TaskPortChanged`. The file defines `TIME_VALUE_TO_TIMEVAL`, profile formatting macros, `get_threads_profile_data`, and a local `hack_task_dyld_info` to stabilize `TASK_DYLD_INFO` layout assumptions.

## Control flow
`TaskPortForProcessID` retries `task_for_pid` up to ten times and caches the resulting task in the owning object. `StartExceptionThread` obtains a valid task port, allocates a receive right, inserts a send right, saves the inferior's existing exception-port state, removes any ignored exception masks, installs the debugserver exception port with `EXCEPTION_DEFAULT | MACH_EXCEPTION_CODES`, and starts `ExceptionThread`.

The exception thread waits on the exception port, optionally with periodic timeouts for watchdog renewal. After the first exception it switches to short timed receives to gather a complete bundle. When the receive times out after at least one exception, it calls `MachProcess::ExceptionMessageBundleComplete` and uses the returned task port in case exec changed it. Each valid exception message is normalized with `CatchExceptionRaise`, checked for task-port changes, counted, and forwarded to `MachProcess::ExceptionMessageReceived`. Interrupts and invalid task ports drive exit and process state updates.

`Resume` reads `TASK_BASIC_INFO`, optionally performs a one-time extra `task_resume` for exec-start-stopped cases, and avoids resuming tasks with zero suspend count. `GetProfileData` composes semicolon-delimited host CPU, task CPU, per-thread CPU/name, memory, memory cap, energy, and CPU cap fields based on the scan mask. Memory APIs delegate to `MachVMMemory` with logging and optional data dumps. Allocation uses `mach_vm_allocate`, applies requested protections, records size by address, and deallocates or zombies allocations depending on debug settings.

## Dependencies
Depends on Mach kernel APIs (`task_suspend`, `task_resume`, `task_info`, `task_threads`, `thread_info`, `mach_msg`, `task_set_exception_ports`, `mach_vm_allocate`, `mach_vm_protect`, `mach_vm_deallocate`, `mach_port_*`), libproc and sysctl profile APIs, optional energy and watchdog frameworks, pthreads/scheduling, `MachException`, `MachProcess`, `MachThread`, `MachVMMemory`, `DNBError`, `DNBLog`, `DNBDataRef`, and `RNBContext::IgnoredExceptions`.

## Integration points
`MachProcess` relies on this file for all task memory access, exception delivery, profiling data, dyld all-image-info lookup, suspend/resume, and task-port changes after exec. `MachThread` is used when profiling maps Mach thread ports to globally unique thread ids. The exception thread is the asynchronous producer for `MachProcess` stop-state decisions.

## Risks
Exception handling is concurrency-sensitive: the receive loop, cancellation, port invalidation, watchdog renewal, task-port changes, and process state updates must remain coordinated. Failure paths in `StartExceptionThread` can leave partially allocated Mach rights unless later cleanup runs. `TaskPortForProcessID` shadows the reference parameter with a local `DNBError err`, which is easy to misread and may limit caller-visible diagnostics. The profile thread deallocates Mach thread ports inside the loop; skipped `continue` paths before deallocation could leak thread send rights. `GetTSD` is not here, but task memory reads can still be affected by breakpoint masking when accessed through `MachProcess` rather than `MachTask`.

## Test/build signals
Build signals include availability of Mach VM, dyld image, libproc, pthread, optional energy, and optional SpringBoard/BKS headers. Runtime validation should cover task suspend/resume with zero and nonzero suspend counts, exception port save/restore, ignored exception masks, exception bundling across multiple threads, exec task-port replacement, profiling scan masks, thread-name collection, memory tags, allocation/deallocation including zombie mode, and dyld all-image-info lookup.
