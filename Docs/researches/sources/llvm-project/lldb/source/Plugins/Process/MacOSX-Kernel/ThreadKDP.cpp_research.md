# Research: sources/llvm-project/lldb/source/Plugins/Process/MacOSX-Kernel/ThreadKDP.cpp

## Purpose
`ThreadKDP.cpp` implements the synthetic thread model used by KDP kernel debugging. KDP exposes effectively one kernel stop context, and this class maps it into LLDB's `Thread` abstraction.

## Important APIs/data structures
Important members are `m_thread_name`, `m_dispatch_queue_name`, `m_thread_dispatch_qaddr`, and `m_cached_stop_info_sp`. Key methods include `GetRegisterContext`, `CreateRegisterContextForFrame`, `RefreshStateAfterStop`, `CalculateStopInfo`, and `SetStopInfoFrom_KDP_EXCEPTION`.

## Control flow
The thread lazily creates an architecture-specific register context based on `CommunicationKDP::GetCPUType`: ARM, ARM64, or x86_64. Frame zero gets a KDP register context; older frames use the unwinder. Stop refresh invalidates registers as needed. KDP exception packets are parsed for exception type/code/subcode and converted to `StopInfoMachException`, with PC adjustment enabled for software breakpoints.

## Dependencies
The file depends on `ProcessKDP`, `CommunicationKDP`, KDP register-context classes, Mach-O CPU constants, LLDB `StopInfo`, unwind/register APIs, and `StopInfoMachException`.

## Integration points
`ProcessKDP::GetKernelThread` creates this thread, and `ProcessKDP::AsyncThread` calls `SetStopInfoFrom_KDP_EXCEPTION` after an exception packet. Register contexts created here are the path for KDP register IO.

## Risks
Unsupported CPU types hit `llvm_unreachable`. The class represents only one protocol thread, so OS-plugin-discovered kernel threads are outside this KDP protocol thread model. Stop parsing only uses the first exception entry.

## Test/build signals
Signals include correct register-context selection for each CPU type, default SIGSTOP stop info, Mach exception conversion, and register invalidation after stops.
