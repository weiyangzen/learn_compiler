# Research: sources/linux/arch/nios2/include/asm/swab.h

## Purpose
This header provides byte-swap helper selection for the Nios II port, typically as inline helpers, ABI definitions, or compile-time constants.

## Important APIs/Data Structures
- Primary callable routines include `__builtin_custom_ini`, `__attribute__`.
- Important macros and constants include `_ASM_NIOS2_SWAB_H`, `__nios2_swab`, `__arch_swab16`, `__arch_swab32`.
- The file is built around dependencies from `<linux/types.h>`, `<asm-generic/swab.h>`.

## Control Flow
- The source is organized around `__builtin_custom_ini`, `__attribute__`, which appear in the order callers or boot paths consume them.

## Dependencies
- Direct include dependencies are `<linux/types.h>`, `<asm-generic/swab.h>`.
- Compile-time behavior is gated by configuration symbols like `CONFIG_NIOS2_CI_SWAB_SUPPORT`, `CONFIG_NIOS2_CI_SWAB_NO`.

## Integration Points
- It shapes the architecture library routines under `sources/linux/arch/nios2/lib/` and their call sites.

## Risks
- These low-level primitives are widely reused, so off-by-one logic, overlap mistakes, or missing barriers can propagate corruption far from the original call site.
- Because this code is architecture-local, many regressions show up only when booting or running the target port rather than in generic host-side tests.

## Test/Build Signals
- Build behavior changes under configuration guards such as `CONFIG_NIOS2_CI_SWAB_SUPPORT`, `CONFIG_NIOS2_CI_SWAB_NO`.
- Link-time visibility of routines like `__builtin_custom_ini`, `__attribute__` is a direct build signal for this file.
- The practical verification path is that the architecture subtree builds cleanly and the surrounding subsystem behaves normally at boot or under basic kernel exercise.
