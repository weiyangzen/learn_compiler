# Research: sources/linux/arch/mips/include/asm/bug.h

## Purpose
Declares architecture-specific constants, macros, inline helpers, and interfaces used by MIPS platform code.

## Important APIs/Data Structures
Functions/macros: BUG, __BUG_ON.
Important macros/constants: __ASM_BUG_H, HAVE_ARCH_BUG, BUG_ON, HAVE_ARCH_BUG_ON.

## Control Flow
There is no runtime control path inside the header itself; instead, callers include it to inline address calculations, feature tests, barrier sequences, or register definitions at compile time.
The effective flow is driven by preprocessor conditionals around macros such as __ASM_BUG_H, HAVE_ARCH_BUG, BUG_ON, HAVE_ARCH_BUG_ON.

## Dependencies
Direct includes: linux/compiler.h, asm/sgidefs.h, asm/break.h, asm-generic/bug.h.

## Integration Points
This header integrates broadly across MIPS architecture code by centralizing constants or inline helpers that other subsystems include directly.

## Risks
Error handling is intentionally hard-fail in places, so malformed firmware data or an unexpected platform match can stop boot completely.
Hardware register assumptions are platform-specific; a wrong constant, mapping, or CPU-feature assumption can produce silent early-boot hangs.

## Test/Build Signals
There are no self-contained tests in this file; the main validation signal is successful configuration, preprocessing, and kernel or image build for the affected MIPS targets.
Breakage typically appears as compile errors, inline asm constraint failures, or subtle runtime regressions in code paths that include this header.
