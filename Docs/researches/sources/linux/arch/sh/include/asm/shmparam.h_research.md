# Research: sources/linux/arch/sh/include/asm/shmparam.h

## Purpose
Defines SH shared-memory attachment alignment requirements.

## Important APIs/Data Structures
- Important macros and constants include `__ASM_SH_SHMPARAM_H`, `SHMLBA`, `__ARCH_FORCE_SHMLBA`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.

## Dependencies
- The file has no direct `#include` lines, so its dependencies are mostly implicit through assembler context, surrounding architecture headers, or external declarations.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.

## Risks
- Because this file lives in architecture-local low-level code, many regressions only appear on SH hardware or emulation rather than in host-side tests.

## Test/Build Signals
- Compile-time consumers should resolve exported constants such as `__ASM_SH_SHMPARAM_H`, `SHMLBA`, `__ARCH_FORCE_SHMLBA` without falling back to generic definitions.
- File shape signal: this header is 19 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
