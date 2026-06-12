# Research: sources/linux/arch/sh/include/asm/romimage-macros.h

## Purpose
Collects assembly macros used when building standalone SH ROM images and boot wrappers.

## Important APIs/Data Structures
- Reusable assembly macro entry points include `LIST`, `ED`, `EW`, `EB`, `WAIT`, `DD`.
- Important macros and constants include `__ROMIMAGE_MACRO_H`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.
- Inline or out-of-line assembly sequences are part of the control path, so register conventions and exception-table annotations matter as much as C structure.

## Dependencies
- The file has no direct `#include` lines, so its dependencies are mostly implicit through assembler context, surrounding architecture headers, or external declarations.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.

## Risks
- Because this file lives in architecture-local low-level code, many regressions only appear on SH hardware or emulation rather than in host-side tests.

## Test/Build Signals
- Compile-time consumers should resolve exported constants such as `__ROMIMAGE_MACRO_H` without falling back to generic definitions.
- File shape signal: this header is 74 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
