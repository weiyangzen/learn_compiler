# Research: sources/linux/arch/sh/include/asm/sram.h

## Purpose
Declares SH on-chip SRAM management helpers.

## Important APIs/Data Structures
- Primary callable routines include `sram_free`.
- Important macros and constants include `__ASM_SRAM_H`.
- Direct include dependencies visible in the file are `<linux/spinlock.h>`, `<linux/genalloc.h>`.

## Control Flow
- The file's executable flow is concentrated in `sram_free`, which are the main entry points other SH code reaches.

## Dependencies
- Direct include dependencies are `<linux/spinlock.h>`, `<linux/genalloc.h>`.
- Compile-time behavior is gated by configuration symbols such as `CONFIG_HAVE_SRAM_POOL`.
- Cross-file linkage is visible through extern declarations like `sram_pool`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.

## Risks
- Because this file lives in architecture-local low-level code, many regressions only appear on SH hardware or emulation rather than in host-side tests.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `sram_free`.
- File shape signal: this header is 39 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
