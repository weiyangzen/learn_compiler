# Research: sources/linux/arch/openrisc/include/asm/bitops/__ffs.h

## Purpose
This header provides find-first-set bit helper for the OpenRISC port, typically as inline helpers, ABI definitions, or compile-time constants.

## Important APIs/Data Structures
- Primary callable routines include `__ffs`.
- Important macros and constants include `__ASM_OPENRISC___FFS_H`.
- The file is built around dependencies from `<asm-generic/bitops/__ffs.h>`.

## Control Flow
- The source is organized around `__ffs`, which appear in the order callers or boot paths consume them.

## Dependencies
- Direct include dependencies are `<asm-generic/bitops/__ffs.h>`.
- Compile-time behavior is gated by configuration symbols like `CONFIG_OPENRISC_HAVE_INST_FF1`.

## Integration Points
- This header is part of the OpenRISC architecture interface exported through `sources/linux/arch/openrisc/include/asm/Kbuild` and selected by `sources/linux/arch/openrisc/Makefile`.

## Risks
- The file encodes architecture-specific assumptions that are easy to break if callers, assembly layouts, or generated offsets change underneath it.
- Because this code is architecture-local, many regressions show up only when booting or running the target port rather than in generic host-side tests.

## Test/Build Signals
- Build behavior changes under configuration guards such as `CONFIG_OPENRISC_HAVE_INST_FF1`.
- Link-time visibility of routines like `__ffs` is a direct build signal for this file.
- The practical verification path is that the architecture subtree builds cleanly and the surrounding subsystem behaves normally at boot or under basic kernel exercise.
