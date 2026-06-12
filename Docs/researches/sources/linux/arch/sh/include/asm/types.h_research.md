# Research: sources/linux/arch/sh/include/asm/types.h

## Purpose
Provides SH primitive type selections and endianness-facing arch type glue.

## Important APIs/Data Structures
- Important macros and constants include `__ASM_SH_TYPES_H`.
- Direct include dependencies visible in the file are `<asm-generic/int-ll64.h>`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.

## Dependencies
- Direct include dependencies are `<asm-generic/int-ll64.h>`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.

## Risks
- Because this file lives in architecture-local low-level code, many regressions only appear on SH hardware or emulation rather than in host-side tests.

## Test/Build Signals
- Compile-time consumers should resolve exported constants such as `__ASM_SH_TYPES_H` without falling back to generic definitions.
- File shape signal: this header is 16 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
