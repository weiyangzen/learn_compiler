# Research: sources/linux/arch/sh/include/asm/spi.h

## Purpose
Declares SH SPI controller platform data and chip-select helper contracts.

## Important APIs/Data Structures
- Key data structures or typed layouts include `struct sh_spi_info`.
- Important macros and constants include `__ASM_SPI_H__`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.

## Dependencies
- The file has no direct `#include` lines, so its dependencies are mostly implicit through assembler context, surrounding architecture headers, or external declarations.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.

## Risks
- Because this file lives in architecture-local low-level code, many regressions only appear on SH hardware or emulation rather than in host-side tests.

## Test/Build Signals
- Compile-time consumers should resolve exported constants such as `__ASM_SPI_H__` without falling back to generic definitions.
- File shape signal: this header is 14 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
