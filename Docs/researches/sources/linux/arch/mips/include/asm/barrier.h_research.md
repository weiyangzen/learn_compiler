# Research: sources/linux/arch/mips/include/asm/barrier.h

## Purpose
For more details.

## Important APIs/Data Structures
Functions/macros: __sync, rmb, wmb, sync_ginv.
Important macros/constants: __ASM_BARRIER_H, rmb, wmb, fast_mb, __fast_iob, mb, iob, smp_mb__before_llsc, __smp_mb__before_llsc, nudge_writes, __smp_mb__after_atomic.

## Control Flow
There is no runtime control path inside the header itself; instead, callers include it to inline address calculations, feature tests, barrier sequences, or register definitions at compile time.
The effective flow is driven by preprocessor conditionals around macros such as __ASM_BARRIER_H, rmb, wmb, fast_mb, __fast_iob, mb, iob, smp_mb__before_llsc.

## Dependencies
Direct includes: asm/addrspace.h, asm/sync.h, asm/wbflush.h, asm-generic/barrier.h.

## Integration Points
This header integrates broadly across MIPS architecture code by centralizing constants or inline helpers that other subsystems include directly.

## Risks
Hardware register assumptions are platform-specific; a wrong constant, mapping, or CPU-feature assumption can produce silent early-boot hangs.

## Test/Build Signals
There are no self-contained tests in this file; the main validation signal is successful configuration, preprocessing, and kernel or image build for the affected MIPS targets.
Breakage typically appears as compile errors, inline asm constraint failures, or subtle runtime regressions in code paths that include this header.
