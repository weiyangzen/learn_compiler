# Research: sources/linux/arch/mips/include/asm/cmpxchg.h

## Purpose
For more details.

## Important APIs/Data Structures
Functions/macros: __arch_xchg, __cmpxchg, __cmpxchg64.
Important macros/constants: __ASM_CMPXCHG_H, __xchg_asm, arch_xchg, __cmpxchg_asm, arch_cmpxchg_local, arch_cmpxchg, arch_cmpxchg64_local, arch_cmpxchg64.

## Control Flow
There is no runtime control path inside the header itself; instead, callers include it to inline address calculations, feature tests, barrier sequences, or register definitions at compile time.
The effective flow is driven by preprocessor conditionals around macros such as __ASM_CMPXCHG_H, __xchg_asm, arch_xchg, __cmpxchg_asm, arch_cmpxchg_local, arch_cmpxchg, arch_cmpxchg64_local, arch_cmpxchg64.

## Dependencies
Direct includes: linux/bug.h, linux/irqflags.h, asm/asm.h, asm/compiler.h, asm/sync.h.
Device-tree manipulation relies on libfdt or OF helpers to validate, mutate, and consume FDT blobs.

## Integration Points
This header integrates broadly across MIPS architecture code by centralizing constants or inline helpers that other subsystems include directly.

## Risks
Error handling is intentionally hard-fail in places, so malformed firmware data or an unexpected platform match can stop boot completely.
Hardware register assumptions are platform-specific; a wrong constant, mapping, or CPU-feature assumption can produce silent early-boot hangs.

## Test/Build Signals
There are no self-contained tests in this file; the main validation signal is successful configuration, preprocessing, and kernel or image build for the affected MIPS targets.
Breakage typically appears as compile errors, inline asm constraint failures, or subtle runtime regressions in code paths that include this header.
