# Research: sources/linux/arch/openrisc/include/asm/io.h

## Purpose
This header provides MMIO and low-level I/O accessor helpers for the OpenRISC port, typically as inline helpers, ABI definitions, or compile-time constants.

## Important APIs/Data Structures
- Important macros and constants include `__ASM_OPENRISC_IO_H`, `IO_SPACE_LIMIT`, `HAVE_ARCH_PIO_SIZE`, `PIO_RESERVED`, `PIO_OFFSET`, `PIO_MASK`.
- The file is built around dependencies from `<linux/types.h>`, `<asm/pgalloc.h>`, `<asm/pgtable.h>`, `<asm-generic/io.h>`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.

## Dependencies
- Direct include dependencies are `<linux/types.h>`, `<asm/pgalloc.h>`, `<asm/pgtable.h>`, `<asm-generic/io.h>`.

## Integration Points
- This header is part of the OpenRISC architecture interface exported through `sources/linux/arch/openrisc/include/asm/Kbuild` and selected by `sources/linux/arch/openrisc/Makefile`.
- It contributes low-level ABI or primitive contracts that other OpenRISC sources compile against once the architecture is enabled in `sources/linux/arch/openrisc/Kconfig`.

## Risks
- The file encodes architecture-specific assumptions that are easy to break if callers, assembly layouts, or generated offsets change underneath it.
- Because this code is architecture-local, many regressions show up only when booting or running the target port rather than in generic host-side tests.

## Test/Build Signals
- Compile-time consumers should resolve macros such as `__ASM_OPENRISC_IO_H`, `IO_SPACE_LIMIT`, `HAVE_ARCH_PIO_SIZE`, `PIO_RESERVED`, `PIO_OFFSET`, `PIO_MASK` without needing fallback generic definitions.
- The practical verification path is that the architecture subtree builds cleanly and the surrounding subsystem behaves normally at boot or under basic kernel exercise.
