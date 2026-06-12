# Research: sources/linux/arch/sh/cchips/hd6446x/Makefile

## Purpose
Build-script fragment for `sources/linux/arch/sh/cchips/hd6446x/Makefile` that selects which SuperH board or boot objects are compiled, and therefore controls which low-level support files enter the final image.

## Important APIs/Data Structures
- Build variables: `obj-$(CONFIG_HD64461)`, `ccflags-y`.
- Referenced build targets or objects: `hd64461.o`.
- Configuration gates: `CONFIG_HD64461`.

## Control Flow
There is no runtime control flow. Kbuild parses the variable assignments in order, merges them with configuration state, and then decides which source files or generated artifacts participate in the build.

## Dependencies
- Build-time file dependencies: `hd64461.o`.
- Build-time config dependencies: `CONFIG_HD64461`.

## Integration Points
- Serves as the companion-chip side of SH board support and is typically selected through the SH chipset Kconfig and Makefile fragments.
- Its main integration point is the build/config pipeline rather than runtime call sites.

## Risks
- A small declarative change can silently alter the build graph, leaving features unbuilt or enabling the wrong board/controller combination.
- Because these files gate low-level code, configuration drift often surfaces only as missing symbols or non-booting hardware images.

## Test/Build Signals
- Primary signal is successful Kbuild evaluation: the referenced objects should appear or disappear exactly as the selected `CONFIG_` symbols require.
- Regressions usually show up as missing-object link errors, unexpected images, or absent board support in the built kernel.
