# Research: sources/linux/arch/sh/lib/Makefile

## Purpose
- Selects the SH architecture support library objects, including generic runtime helpers, optimized memory routines, and optional MMU/ftrace pieces.

## Important APIs/Data Structures
- Important object groups are encoded in variables such as `lib-y`, `obj-y`, `memcpy-y`, `memset-y`, and `udivsi3-y`.

## Control Flow
- Kbuild expands CPU/config-dependent variables, then pulls in the chosen memcpy/memset/division implementations together with optional `copy_page`, `__clear_user`, `mcount`, and I/O helpers.

## Dependencies
- Depends on `CONFIG_*` knobs such as `CONFIG_MMU`, `CONFIG_MCOUNT`, CPU subtype selectors, and the corresponding assembly/C implementation files in `arch/sh/lib`.
- Kbuild selection visible in this file includes: lib-y  = delay.o memmove.o memchr.o \; obj-y += movmem.o ashlsi3.o ashrsi3.o ashiftrt.o lshrsi3.o udiv_qrnnd.o; obj-y				+= io.o; lib-$(CONFIG_MMU)		+= copy_page.o __clear_user.o; lib-$(CONFIG_MCOUNT)		+= mcount.o; lib-y				+= $(memcpy-y) $(memset-y) $(udivsi3-y).

## Integration Points
- Determines which low-level helper routines the rest of arch/sh links against.

## Risks
- A wrong object selection can create duplicate symbols, missing runtime helpers, or suboptimal CPU-specific routines.

## Test/Build Signals
- File size is 30 lines, which is a rough signal of maintenance complexity and review surface.
- The make variables themselves are the build signal; validation comes from successful arch/sh link and runtime coverage of memcpy/division/ftrace paths.
