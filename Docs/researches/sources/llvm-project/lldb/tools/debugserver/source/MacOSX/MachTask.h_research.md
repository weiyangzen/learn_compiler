# Research: sources/llvm-project/lldb/tools/debugserver/source/MacOSX/MachTask.h

## Purpose
Declares `MachTask`, the debugserver abstraction for an inferior Mach task. It owns the task port, task-level suspend/resume, memory operations, exception-port installation/restoration, profiling data, dyld all-image-info lookup, task-port refresh, and remote memory allocations.

## Important APIs/data structures
Defines `MachMallocEventId`, `MachMallocEventType`, and `MachMallocEvent` for malloc event metadata. `MachTask` exposes lifecycle methods (`Clear`, destructor), task execution control (`Suspend`, `Resume`, `TaskWillExecProcessesSuspended`), memory APIs (`ReadMemory`, `WriteMemory`, `GetMemoryRegionInfo`, `GetMemoryTags`, `AllocateMemory`, `DeallocateMemory`, `ClearAllocations`), exception APIs (`ExceptionPort`, `ExceptionPortIsValid`, `SaveExceptionPortInfo`, `RestoreExceptionPortInfo`, `StartExceptionThread`, `ShutDownExceptionThread`, static `ExceptionThread`), task-port APIs (`TaskPort`, `TaskPortForProcessID`, `TaskPortChanged`, `IsValid`, `BasicInfo`), and profiling/dyld helpers (`GetProfileData`, `GetDYLDAllImageInfosAddress`, `PageSize`).

Internal state includes the owning `MachProcess *m_process`, current `task_t m_task`, `MachVMMemory m_vm_memory`, saved `MachException::PortInfo m_exc_port_info`, exception thread id and receive port, exec suspend flags (`m_exec_will_be_suspended`, `m_do_double_resume`), and a map of remote allocations from address to size. Copy and assignment are deleted.

## Control flow
The header establishes ownership boundaries: `MachProcess` asks `MachTask` for task-port and memory services, while `MachTask` calls back to its `MachProcess` from the exception thread. Exception setup is intended to save existing exception ports, install debugserver's port, spawn a monitoring thread, and later restore/deallocate everything during shutdown. Allocation APIs track sizes because Mach deallocation needs the original allocation extent.

## Dependencies
Depends on `DNBDefs.h` for debugserver scalar types and memory permission constants, `MachException.h` for exception port save/restore and message handling, `MachVMMemory.h` for robust task memory access, `RNBContext.h` for ignored-exception configuration, Mach kernel types from `<mach/mach.h>`, sockets headers, STL map/string, and the forward-declared `MachProcess`.

## Integration points
`MachTask` is embedded by `MachProcess` and is the low-level provider behind process memory APIs, profiling, dyld info, task state, and exception delivery. `MachThread` indirectly depends on it via `MachProcess::Task()` when resolving inferior Mach port names or reading thread-related memory.

## Risks
The class stores raw Mach ports and pthread identifiers, so shutdown ordering matters. `m_task` can change across exec, and clients must use `TaskPortChanged`/`TaskPortForProcessID` paths rather than assuming the old port remains valid. The double-resume flags encode an exec-start-suspended workaround that can easily become wrong if launch or Mach-O segment detection changes. Allocation tracking is local only and is cleared on exec without deallocating, so ownership semantics need to be understood by callers.

## Test/build signals
Header build checks should include Objective-C++ translation units that include Mach headers and LLDB debugserver support headers. Behavioral tests should exercise exception thread startup/shutdown, ignored exception masks, task-port refresh after exec, memory read/write and tags through `MachVMMemory`, allocation/deallocation bookkeeping, profiling strings, and the double-resume path for exec-start-suspended processes.
