# Research: sources/linux/arch/sh/boot/romimage/Makefile

## Purpose
Build-script fragment for `sources/linux/arch/sh/boot/romimage/Makefile` that selects which SuperH board or boot objects are compiled, and therefore controls which low-level support files enter the final image.

## Important APIs/Data Structures
- Build variables: `targets`, `load-y`, `mmcif-load-$(CONFIG_CPU_SUBTYPE_SH7724)`, `mmcif-obj-$(CONFIG_CPU_SUBTYPE_SH7724)`, `load-$(CONFIG_ROMIMAGE_MMCIF)`, `obj-$(CONFIG_ROMIMAGE_MMCIF)`, `LDFLAGS_vmlinux`, `OBJCOPYFLAGS`, ....
- Referenced build targets or objects: `head.o`, `zeropage.bin`, `piggy.o`, `/mmcif-sh7724.o`.
- Configuration gates: `CONFIG_CPU_SUBTYPE_SH7724`, `CONFIG_ROMIMAGE_MMCIF`.

## Control Flow
There is no runtime control flow. Kbuild parses the variable assignments in order, merges them with configuration state, and then decides which source files or generated artifacts participate in the build.

## Dependencies
- Build-time file dependencies: `head.o`, `zeropage.bin`, `piggy.o`, `/mmcif-sh7724.o`.
- Build-time config dependencies: `CONFIG_CPU_SUBTYPE_SH7724`, `CONFIG_ROMIMAGE_MMCIF`.

## Integration Points
- Integrates with the ROM-image boot path, where the entry assembly and medium-specific loader cooperate to fetch the kernel payload.
- Its main integration point is the build/config pipeline rather than runtime call sites.

## Risks
- A small declarative change can silently alter the build graph, leaving features unbuilt or enabling the wrong board/controller combination.
- Because these files gate low-level code, configuration drift often surfaces only as missing symbols or non-booting hardware images.

## Test/Build Signals
- Primary signal is successful Kbuild evaluation: the referenced objects should appear or disappear exactly as the selected `CONFIG_` symbols require.
- Regressions usually show up as missing-object link errors, unexpected images, or absent board support in the built kernel.
