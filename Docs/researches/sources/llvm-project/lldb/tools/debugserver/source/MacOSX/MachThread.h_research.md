# Research: sources/llvm-project/lldb/tools/debugserver/source/MacOSX/MachThread.h

## Purpose
Declares `MachThread`, the per-thread object used by macOS debugserver to represent a Mach thread, expose register and stop-state APIs, control per-thread suspend/resume, and provide thread metadata such as pthread pointer, dispatch queue pointer, TSD address, name, and requested QoS.

## Important APIs/data structures
Public APIs cover process/thread identity (`Process`, `ProcessID`, `ThreadID`, `MachPortNumber`, `InferiorThreadID`, `SequenceID`), validity checks, suspend/resume and suspend-count repair, register state (`GetRegisterState`, `SetRegisterState`, `GetPC`, `SetPC`, `GetSP`, register-set metadata, value access, context get/set, save/restore), breakpoint/watchpoint hardware operations, state and resume/stop hooks (`ThreadWillResume`, `ShouldStop`, `IsStepping`, `ThreadDidStop`, `NotifyException`, `GetStopException`), thread info (`GetBasicInfo`, `GetExtendedInfo`, `GetBasicInfoAsString`, `GetName`), pthread/dispatch/TSD/QoS helpers, and static global thread-id lookup.

Members include the owning `MachProcess *`, globally unique thread id, debugserver Mach port number, sequential id, guarded `nub_state_t`, cached `thread_basic_info`, signed suspend-count adjustment, best stop exception, `std::unique_ptr<DNBArchProtocol>`, register-set metadata, cached extended info, dispatch queue name, inferior bitness flag, and a function pointer for `_pthread_qos_class_decode`. `MachThreadSP` aliases `std::shared_ptr<MachThread>`.

## Control flow
The declaration separates generic thread orchestration from architecture-specific behavior: `MachThread` owns state transitions and Mach thread bookkeeping, while `DNBArchProtocol` supplies register access, stepping, and hardware breakpoint/watchpoint implementation. `MachThreadList` is a friend and is expected to construct, update, and query these objects as the process stops and resumes.

## Dependencies
Depends on STL mutex/string/vector/memory through included headers, Darwin `libproc`, Mach, pthread, signal types, `DNBArch.h`, `DNBRegisterInfo.h`, `MachException.h`, `ThreadInfo.h`, and forward declarations for `DNBBreakpoint`, `MachProcess`, and `MachThreadList`.

## Integration points
`MachProcess` forwards most public debugger operations to `MachThreadList`, which in turn uses this class. Architecture-specific plugins are reached through `GetArchProtocol`. Stop exceptions integrate with `MachException::Data`; breakpoints/watchpoints integrate with `DNBBreakpoint`; QoS metadata integrates with `ThreadInfo::QoS`; register metadata and values feed remote protocol register packets.

## Risks
The header exposes many low-level operations that assume a valid Mach port and live process pointer; callers need to check validity and process lifetime. The signed `m_suspend_count` encodes both extra suspends and extra resumes, which is compact but easy to misuse. Cached basic and extended info can become stale unless refreshed at the right stop points. `m_reg_sets` points into architecture-owned metadata, so the architecture object must outlive all register-set uses.

## Test/build signals
Compile coverage should include all supported debugserver architectures because the constructor depends on `DNBArchProtocol::Create`. Behavioral tests should verify state locking under concurrent exception/resume paths, register metadata and context operations, suspend-count restoration, hardware breakpoint/watchpoint wrappers, stop exception precedence, thread name and QoS reporting, and 32-bit versus 64-bit pthread/dispatch/TSD memory reads.
