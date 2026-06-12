# Research: sources/linux/arch/openrisc/include/asm/fixmap.h

## Purpose
This header provides fixed virtual mapping slot layout for the OpenRISC port, typically as inline helpers, ABI definitions, or compile-time constants.

## Important APIs/Data Structures
- Key types or state carriers include `fixed_addresses`.
- Important macros and constants include `__ASM_OPENRISC_FIXMAP_H`, `FIXADDR_TOP`, `FIXADDR_SIZE`, `FIXADDR_START`, `FIXMAP_PAGE_IO`.
- The file is built around dependencies from `<linux/kernel.h>`, `<linux/bug.h>`, `<asm/page.h>`, `<asm-generic/fixmap.h>`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.

## Dependencies
- Direct include dependencies are `<linux/kernel.h>`, `<linux/bug.h>`, `<asm/page.h>`, `<asm-generic/fixmap.h>`.
- Cross-file linkage is visible through declarations such as `__set_fixmap`.

## Integration Points
- This header is part of the OpenRISC architecture interface exported through `sources/linux/arch/openrisc/include/asm/Kbuild` and selected by `sources/linux/arch/openrisc/Makefile`.

## Risks
- The file encodes architecture-specific assumptions that are easy to break if callers, assembly layouts, or generated offsets change underneath it.
- Because this code is architecture-local, many regressions show up only when booting or running the target port rather than in generic host-side tests.

## Test/Build Signals
- Compile-time consumers should resolve macros such as `__ASM_OPENRISC_FIXMAP_H`, `FIXADDR_TOP`, `FIXADDR_SIZE`, `FIXADDR_START`, `FIXMAP_PAGE_IO` without needing fallback generic definitions.
- The practical verification path is that the architecture subtree builds cleanly and the surrounding subsystem behaves normally at boot or under basic kernel exercise.
