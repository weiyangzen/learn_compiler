# Research: sources/linux/arch/parisc/include/asm/string.h

## Purpose
Declares the PA-RISC architecture overrides for `memset()` and `memcpy()` so generic kernel code can use arch-provided implementations.

## Important APIs/Data Structures
Key callable interfaces are `memset`, `memcpy`. Important macros/constants include `_PA_STRING_H_`, `__HAVE_ARCH_MEMSET`, `__HAVE_ARCH_MEMCPY`.

## Control Flow
There is no runtime path in this header; its control flow is entirely compile-time and preprocessor-driven. Conditional blocks choose the ABI width, feature-specific declarations, or architecture-specific inline helper body that downstream code will see.

## Dependencies
Dependencies are mostly architectural convention and nearby PA-RISC source files rather than direct include relationships within this file.

## Integration Points
The header integrates with other PA-RISC architecture code, especially low-level entry, MM, scheduling, and platform support files that include it to share constants or inline helpers.

## Risks
This file sits close to architecture internals, so mismatches with the corresponding assembly, CPU conventions, or generic kernel expectations can cause low-level failures that are hard to diagnose.

## Test/Build Signals
The main build signal is successful inclusion by PA-RISC code and, where inline assembly is involved, successful assembly under the relevant 32-bit or 64-bit configuration. Runtime confidence comes from the subsystems that rely on these declarations.
