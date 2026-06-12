# Research: sources/llvm-project/lldb/tools/debugserver/source/MacOSX/MachThread.cpp

## Purpose
Implements debugserver's per-thread Mach abstraction. It tracks thread identity, suspend bookkeeping, debugger-visible state, stop exceptions, register access through the architecture plugin, breakpoint/watchpoint hardware operations, thread metadata, pthread/dispatch queue pointers, TSD lookup, and requested QoS decoding.

## Important APIs/data structures
Key methods include construction/destruction, `Suspend`, `Resume`, `SetSuspendCountBeforeResume`, `RestoreSuspendCountAfterStop`, `InferiorThreadID`, `IsUserReady`, `GetBasicInfo`, `GetExtendedInfo`, register and PC/SP accessors, `ThreadWillResume`, `ThreadDidStop`, `ShouldStop`, `NotifyException`, state accessors, register-set enumeration/value/context save/restore, hardware breakpoint/watchpoint enable/disable, `GetName`, `GetGloballyUniqueThreadIDForMachPortID`, `GetPThreadT`, `GetDispatchQueueT`, `GetTSDAddressForThread`, and `GetRequestedQoS`. The constructor creates `DNBArchProtocol`, captures register-set metadata, resolves `_pthread_qos_class_decode`, and initializes basic thread info.

## Control flow
Resume preparation is suspend-count based. If other threads are intentionally stopped, `SetSuspendCountBeforeResume` reads the kernel suspend count, resumes that many times, and records a negative adjustment so `RestoreSuspendCountAfterStop` can restore the prior suspend state. Otherwise it resumes only the suspensions debugserver added. `ThreadWillResume` optionally sets PC, updates the intended state, suspends/runs/steps according to `DNBThreadResumeAction`, tells the architecture plugin, and clears the stop exception.

When a stop occurs, `ThreadDidStop` lets the architecture plugin clean up, restores suspend counts, refreshes basic info, and marks the thread stopped or suspended. `ShouldStop` reports true for current breakpoints or valid stop exceptions, but allows additional stepping when the architecture plugin says a step is incomplete or when a running thread is stepping over a breakpoint. `NotifyException` gives architecture-specific code first chance to process the Mach exception, then records the best exception reason.

Thread metadata flows through Mach `thread_info`. `InferiorThreadID` maps debugserver's send right back to the inferior task's port name. `GetPThreadT` and `GetDispatchQueueT` dereference addresses from `THREAD_IDENTIFIER_INFO` using process memory reads. `GetTSDAddressForThread` computes or reads a TSD base using libpthread offsets supplied by LLDB. `GetRequestedQoS` reads a priority slot from TSD and decodes it with `_pthread_qos_class_decode`.

## Dependencies
Depends on `MachThread.h`, `MachProcess`, `MachTask` through `m_process->Task()`, `DNBArchProtocol`, `DNBRegisterInfo`, `DNBBreakpoint`, `DNBThreadResumeAction`, `MachException`, `ThreadInfo`, Mach thread APIs (`thread_suspend`, `thread_resume`, `thread_info`, `mach_port_names`, `mach_port_extract_right`, `vm_deallocate`), pthread QoS SPI via `dlsym`, and LLDB/debugserver logging/error helpers.

## Integration points
Instances are owned by `MachThreadList` and reached through `MachProcess` thread/register APIs. The architecture plugin owns register-state implementation and architecture-specific exception semantics. Breakpoint/watchpoint operations integrate with `MachProcess` collections and may set hardware state per thread or task. Thread info helpers feed remote protocol requests for names, dispatch queues, pthread ids, TSD, QoS, and stop reasons.

## Risks
Suspend count repair is delicate and can leave threads over- or under-suspended if kernel state changes unexpectedly. `GetBasicInfoAsString` computes `system` from `user_time` rather than `system_time`, which appears suspicious for diagnostics. `InferiorThreadID` iterates all Mach port names and temporarily extracts rights, so leaks or privilege failures can affect accuracy. `GetTSDAddressForThread` has two checks for `plo_pthread_tsd_entry_size == 4`; the second path reads 8 bytes and likely intended `== 8`. Thread metadata offsets are supplied externally and can produce invalid memory reads when mismatched to libpthread/runtime versions.

## Test/build signals
Runtime checks should cover thread suspend/resume restoration with both all-stop and non-stop-like resume patterns, single stepping over breakpoints, multiple exception reasons on one thread, hardware breakpoint/watchpoint propagation, register context save/restore for each supported architecture, thread name refresh, inferior port-name lookup, pthread/dispatch queue pointer reads on 32-bit and 64-bit inferiors, TSD/QoS decoding, and invalid Mach port handling.
