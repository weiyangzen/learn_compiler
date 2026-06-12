# Research: sources/llvm-project/lldb/source/Plugins/Process/MacOSX-Kernel/RegisterContextKDP_arm.cpp

## Purpose
`RegisterContextKDP_arm.cpp` implements the ARM KDP register context by adapting Darwin ARM register-set reads and writes to KDP register packets.

## Important APIs/data structures
The file defines `RegisterContextKDP_arm` construction/destruction and overrides for `DoReadGPR`, `DoReadFPU`, `DoReadEXC`, `DoReadDBG`, `DoWriteGPR`, `DoWriteFPU`, `DoWriteEXC`, and `DoWriteDBG`. It uses Darwin ARM register structures and register-set flavor constants inherited from `RegisterContextDarwin_arm`.

## Control flow
Each read/write obtains the owning `ProcessKDP` through `CalculateProcess`, then calls `CommunicationKDP::SendRequestReadRegisters` or `SendRequestWriteRegisters` with the thread ID, concrete register set flavor, buffer pointer, and size. Success returns `0`; missing process, packet failure, or status failure returns `-1`.

## Dependencies
The implementation depends on `RegisterContextKDP_arm.h`, `ProcessKDP`, `ThreadKDP`, LLDB `ProcessSP`, and the Darwin ARM base register context.

## Integration points
`ThreadKDP::CreateRegisterContextForFrame` selects this class when KDP host info reports `CPU_TYPE_ARM`. `ProcessKDP::DoResume` uses the register context for hardware single-step toggling.

## Risks
All errors collapse to `-1`, so diagnostics depend on lower-level KDP logs. The register-set flavor and structure layout must match the remote kernel's KDP ABI.

## Test/build signals
Build signals include Darwin ARM register context availability. Functional signals include successful KDP GPR/FPU/EXC/DBG reads and writes and correct behavior when KDP returns fewer or failed bytes.
