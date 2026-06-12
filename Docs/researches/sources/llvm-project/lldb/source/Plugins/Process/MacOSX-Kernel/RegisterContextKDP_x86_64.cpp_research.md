# Research: sources/llvm-project/lldb/source/Plugins/Process/MacOSX-Kernel/RegisterContextKDP_x86_64.cpp

## Purpose
`RegisterContextKDP_x86_64.cpp` implements the x86_64 KDP register context, adapting Darwin x86_64 register-set operations to KDP read/write register packets.

## Important APIs/data structures
The file defines `RegisterContextKDP_x86_64` construction/destruction and overrides GPR, FPU, and EXC read/write hooks. Unlike ARM/ARM64, there is no DBG hook in this class.

## Control flow
Each hook calculates the process, casts it to `ProcessKDP`, and sends a KDP register read or write for the matching flavor and buffer. It returns `0` on successful packet and status completion, otherwise `-1`.

## Dependencies
It depends on `RegisterContextKDP_x86_64.h`, `ProcessKDP`, `ThreadKDP`, LLDB process smart pointers, and `RegisterContextDarwin_x86_64`.

## Integration points
`ThreadKDP` chooses this context for `CPU_TYPE_X86_64`. Stop-info handling may require PC adjustment for software breakpoints, which is handled by Mach exception stop-info logic after registers are available.

## Risks
The remote KDP register flavor layout must match the local Darwin x86_64 base class structures. Errors lack detail at this layer.

## Test/build signals
Build signals include Darwin x86_64 register context compatibility. Runtime signals include GPR/FPU/EXC register access and KDP step/resume behavior on x86_64 kernels.
