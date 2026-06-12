# Research: sources/linux/arch/sh/include/asm/smc37c93x.h

## Purpose
Defines register and device constants for the SMC37C93x Super I/O companion.

## Important APIs/Data Structures
- Important macros and constants include `__ASM_SH_SMC37C93X_H`, `FDC_PRIMARY_BASE`, `IDE1_PRIMARY_BASE`, `IDE1_SECONDARY_BASE`, `PARPORT_PRIMARY_BASE`, `COM1_PRIMARY_BASE`, `COM2_PRIMARY_BASE`, `RTC_PRIMARY_BASE`, ....

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.

## Dependencies
- The file has no direct `#include` lines, so its dependencies are mostly implicit through assembler context, surrounding architecture headers, or external declarations.
- Compile-time behavior is gated by configuration symbols such as `CONFIG_ENTER`, `CONFIG_EXIT`, `CONFIG_PORT`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.

## Risks
- Because this file lives in architecture-local low-level code, many regressions only appear on SH hardware or emulation rather than in host-side tests.

## Test/Build Signals
- Compile-time consumers should resolve exported constants such as `__ASM_SH_SMC37C93X_H`, `FDC_PRIMARY_BASE`, `IDE1_PRIMARY_BASE`, `IDE1_SECONDARY_BASE`, `PARPORT_PRIMARY_BASE`, `COM1_PRIMARY_BASE`, ... without falling back to generic definitions.
- File shape signal: this header is 191 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
