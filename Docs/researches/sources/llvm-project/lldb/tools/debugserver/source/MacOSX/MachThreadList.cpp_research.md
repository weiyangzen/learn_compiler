# Research: sources/llvm-project/lldb/tools/debugserver/source/MacOSX/MachThreadList.cpp

## Purpose
`MachThreadList.cpp` implements debugserver's process-local collection of `MachThread` objects. It translates between LLDB-facing thread IDs and Mach thread ports, keeps the current stopped thread, forwards register/thread metadata requests, updates the list from `task_threads`, and coordinates per-thread resume/stop handling.

## Important APIs and Data Structures
The core container is `m_threads`, a `std::vector<MachThreadSP>` protected by `m_threads_mutex`. `m_current_thread` caches the selected stopped thread, and `m_is_64_bit` records architecture width discovered from `sysctl(KERN_PROC_PID)`. Public methods forward to `MachThread` for register values, register contexts, pthread/dispatch/TSD addresses, QoS, stop info, hardware breakpoints, and hardware watchpoints.

## Control Flow
Most query APIs look up a `MachThreadSP` by LLDB thread ID or Mach port and return a default value when absent. `UpdateThreadList` optionally detects architecture on the first stop, calls `task_threads`, creates new `MachThread` instances for unknown Mach ports, retains existing objects by globally unique thread ID, filters new threads through `IsUserReady`, swaps the current collection, clears the current-thread cache, and deallocates the Mach-allocated thread array. `ProcessWillResume` refreshes threads, handles newly discovered threads specially, and applies `DNBThreadResumeActions`. `ProcessDidStop` refreshes threads and calls `ThreadDidStop` on each one. `ShouldStop` asks threads in order until one requires client notification.

## Dependencies
This file depends on `MachThread`, `MachProcess`, `MachException`, `DNBArchProtocol`, `DNBThreadResumeActions`, `DNBBreakpoint`, `DNBError`, `DNBLog`, Mach task/thread APIs, and `sysctl`.

## Integration Points
`MachProcess` owns the task and stop count used for thread enumeration. `MachThread` owns architecture-specific register access and stop-exception state. `DNBArchProtocol::SetArchitecture` is initialized here after process bitness is determined. Hardware breakpoint/watchpoint operations are broadcast across all known threads and use the first thread to prime task-level debug state.

## Risks
Thread identity depends on `MachThread::GetGloballyUniqueThreadIDForMachPortID`, so collisions or failed lookup would corrupt reuse/removal behavior. `GetIdentifierInfo` calls `thread_info` even if no matching thread was found, yielding Mach port `0`. Hardware breakpoint changes are transactional only to the extent that earlier threads can roll back via `RollbackTransForHWP`; later failures can still leave task/debug state edge cases. `CurrentThread` chooses the first thread with a valid exception, which may not match user expectations when multiple exceptions are pending.

## Test and Build Signals
Build coverage requires Darwin/Mach headers and debugserver dependencies. Behavioral signals are LLDB debugserver tests that enumerate threads, resume one thread while dispatch/kernel-created threads appear, read/write registers, report stop reasons, and set/clear hardware breakpoints or watchpoints across multi-threaded inferiors.
