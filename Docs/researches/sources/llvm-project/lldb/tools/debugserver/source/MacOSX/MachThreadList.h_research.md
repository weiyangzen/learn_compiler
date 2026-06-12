# Research: sources/llvm-project/lldb/tools/debugserver/source/MacOSX/MachThreadList.h

## Purpose
`MachThreadList.h` declares the thread-list facade used by debugserver's Darwin process implementation. It exposes thread lookup, register access, stop-state handling, resume/stop notifications, thread metadata, and hardware debug-resource operations over a protected collection of `MachThread` instances.

## Important APIs and Data Structures
`MachThreadList` owns `collection m_threads`, `std::recursive_mutex m_threads_mutex`, `MachThreadSP m_current_thread`, and `bool m_is_64_bit`. Important APIs include `UpdateThreadList`, `ProcessWillResume`, `ProcessDidStop`, `NotifyException`, `ShouldStop`, `GetThreadByID`, `GetThreadByMachPortNumber`, register context save/restore methods, and hardware breakpoint/watchpoint enable/disable methods. `HardwareBreakpointAction` is the internal enum used to share the broadcast implementation.

## Control Flow
The header separates public query/control methods from protected implementation details. Public methods provide LLDB/debugserver-facing operations keyed by `nub_thread_t`; protected methods manage the underlying vector and shared hardware-debug action path. `CurrentThread` and `SetCurrentThread` form the current-thread selection path, while `ProcessWillResume` and `ProcessDidStop` form the lifecycle path around inferior execution.

## Dependencies
The class includes `MachThread.h` and `ThreadInfo.h`, and forward-declares `DNBThreadResumeActions`. It also relies on types from debugserver's DNB layer and Mach thread/task definitions exposed by included headers.

## Integration Points
`MachProcess` calls into this class when the inferior stops or resumes. LLDB remote protocol handlers can query thread IDs, names, stop reasons, register data, and QoS through this facade rather than managing `MachThread` objects directly. Architecture-specific implementations are reached indirectly through `MachThread` register and hardware debug APIs.

## Risks
The class exposes raw index-based access through `ThreadIDAtIndex`, so callers must tolerate invalid IDs for out-of-range indices. `collection` is vector-based, making lookups linear by thread ID or Mach port. Recursive locking avoids some reentry deadlocks but can hide overly broad critical sections. Because the current thread is cached as a shared pointer, stale selection must be cleared when the thread list is refreshed.

## Test and Build Signals
Header-level build signals include successful compilation with `MachThread.h`, `ThreadInfo.h`, and DNB/Mach type definitions. Functional coverage should exercise thread enumeration, current-thread selection, stop notification, register forwarding, and hardware breakpoint/watchpoint forwarding through `MachProcess`.
