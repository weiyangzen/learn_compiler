# Research: sources/linux/arch/sh/include/asm/watchdog.h

## Purpose
Selects the CPU-specific watchdog register definitions.

## Important APIs/Data Structures
- Primary callable routines include `sh_wdt_write_cnt`, `sh_wdt_write_bst`, `sh_wdt_write_csr`.
- Important macros and constants include `__ASM_SH_WATCHDOG_H`, `WTCNT_HIGH`, `WTCSR_HIGH`, `WTCSR_CKS2`, `WTCSR_CKS1`, `WTCSR_CKS0`, `WTCSR_CKS_32`, `WTCSR_CKS_64`, ....
- Direct include dependencies visible in the file are `<linux/types.h>`, `<linux/io.h>`, `<cpu/watchdog.h>`.

## Control Flow
- The file's executable flow is concentrated in `sh_wdt_write_cnt`, `sh_wdt_write_bst`, `sh_wdt_write_csr`, which are the main entry points other SH code reaches.

## Dependencies
- Direct include dependencies are `<linux/types.h>`, `<linux/io.h>`, `<cpu/watchdog.h>`.
- Compile-time behavior is gated by configuration symbols such as `CONFIG_CPU_SUBTYPE_SH7780`, `CONFIG_CPU_SUBTYPE_SH7785`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.

## Risks
- Because this file lives in architecture-local low-level code, many regressions only appear on SH hardware or emulation rather than in host-side tests.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `sh_wdt_write_cnt`, `sh_wdt_write_bst`, `sh_wdt_write_csr`.
- File shape signal: this header is 159 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
