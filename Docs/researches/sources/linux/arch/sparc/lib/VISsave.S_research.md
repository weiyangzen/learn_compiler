# Research: sources/linux/arch/sparc/lib/VISsave.S

## Purpose
Support routine for VIS assembly macros that saves the current FPU/VIS state into the current thread structure before a VIS routine dirties it.

## Important APIs/Data Structures
- Public entry point: `VISenter`.
- Important thread-info fields referenced directly: `TI_FPDEPTH`, `TI_FPSAVED`, `TI_XFSR`, `TI_GSR`, and `TI_FPREGS`.

## Control Flow
The function inspects the current floating-point nesting depth, decides whether the current save area is the top-level thread save area or a deeper nested one, stores FSR/GSR bookkeeping, and then block-stores the lower and/or upper halves of the FP register file depending on the FPRS bits. It returns by jumping back through `%g7`, which is why the surrounding VIS macros treat it like a specialized call gate instead of a normal subroutine.

## Dependencies
Dependencies are `linux/export.h`, `linux/linkage.h`, `asm/asi.h`, `asm/page.h`, `asm/ptrace.h`, `asm/visasm.h`, `asm/thread_info.h`; the routine also assumes the surrounding VIS macros follow its calling convention. Build-visible context: `lib-$(CONFIG_SPARC64) += VISsave.o`

## Integration Points
This file is a central service point for the VIS-heavy memcpy/page routines elsewhere in `arch/sparc/lib`.

## Risks
State-save code is extremely sensitive to nesting depth, FPRS interpretation, and the exact memory layout of the thread-info FP save area.

## Test/Build Signals
The source is 84 lines long and exposes 1 locally visible symbol(s). Observable implementation traits in the file are ASI-aware memory access, VIS/FPU-assisted paths, explicit memory barriers, register window saves. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
