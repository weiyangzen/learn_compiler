# Research: sources/linux/arch/openrisc/include/asm/fpu.h

## Purpose
This header provides OpenRISC FPU capability and state helpers for the OpenRISC port, typically as inline helpers, ABI definitions, or compile-time constants.

## Important APIs/Data Structures
- Primary callable routines include `save_fpu`, `restore_fpu`.
- Important macros and constants include `__ASM_OPENRISC_FPU_H`, `save_fpu`, `restore_fpu`.

## Control Flow
- The source is organized around `save_fpu`, `restore_fpu`, which appear in the order callers or boot paths consume them.

## Dependencies
- Compile-time behavior is gated by configuration symbols like `CONFIG_FPU`.

## Integration Points
- This header is part of the OpenRISC architecture interface exported through `sources/linux/arch/openrisc/include/asm/Kbuild` and selected by `sources/linux/arch/openrisc/Makefile`.
- It contributes low-level ABI or primitive contracts that other OpenRISC sources compile against once the architecture is enabled in `sources/linux/arch/openrisc/Kconfig`.

## Risks
- The file encodes architecture-specific assumptions that are easy to break if callers, assembly layouts, or generated offsets change underneath it.
- Because this code is architecture-local, many regressions show up only when booting or running the target port rather than in generic host-side tests.

## Test/Build Signals
- Build behavior changes under configuration guards such as `CONFIG_FPU`.
- Link-time visibility of routines like `save_fpu`, `restore_fpu` is a direct build signal for this file.
- The practical verification path is that the architecture subtree builds cleanly and the surrounding subsystem behaves normally at boot or under basic kernel exercise.
