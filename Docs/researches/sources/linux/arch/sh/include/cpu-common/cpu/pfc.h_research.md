# Research: sources/linux/arch/sh/include/cpu-common/cpu/pfc.h

## Purpose
Declares the generic SH pin-function-controller registration API used by board and SoC pinmux code.

## Important APIs/Data Structures
- Primary callable routines include `sh_pfc_register`.
- Important macros and constants include `__ARCH_SH_CPU_PFC_H__`.
- Direct include dependencies visible in the file are `<linux/types.h>`.

## Control Flow
- The file's executable flow is concentrated in `sh_pfc_register`, which are the main entry points other SH code reaches.

## Dependencies
- Direct include dependencies are `<linux/types.h>`.
- CPU-family headers in this subtree are typically consumed through higher-level `asm/` selector headers, so they depend on the active SH CPU family chosen at build time.

## Integration Points
- This CPU-specific header feeds the SH architecture selector headers, board support code, or drivers for the matching SoC family.

## Risks
- Because this file lives in architecture-local low-level code, many regressions only appear on SH hardware or emulation rather than in host-side tests.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `sh_pfc_register`.
- File shape signal: this header is 18 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
