# Research: sources/linux/arch/arm64/include/asm/fpu.h

## Purpose
Implements the generic kernel FPU enter/exit hooks for arm64 by delegating to the NEON save/restore interface and disabling preemption around the critical section.

## Important APIs/Data Structures
- Functions and entry points: `kernel_fpu_begin`, `kernel_fpu_end`.
- Important macros/constants: `__ASM_FPU_H`, `kernel_fpu_available`.

## Control Flow
The flow is intentionally small: assert task context, disable preemption, begin NEON use, then end NEON use and re-enable preemption.

## Dependencies
- Direct header dependencies: `<linux/preempt.h>`, `<asm/neon.h>`.

## Integration Points
Provides the generic `kernel_fpu_*` contract expected by crypto and other in-kernel vector users.

## Risks
Kernel vector use outside the guarded begin/end region would trample task FP state.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target.
