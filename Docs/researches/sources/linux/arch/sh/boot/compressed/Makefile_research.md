# Research: sources/linux/arch/sh/boot/compressed/Makefile

## Purpose
Build-script fragment for `sources/linux/arch/sh/boot/compressed/Makefile` that selects which SuperH board or boot objects are compiled, and therefore controls which low-level support files enter the final image.

## Important APIs/Data Structures
- Build variables: `OBJECTS`, `targets`, `IMAGE_OFFSET`, `ccflags-remove-$(CONFIG_MCOUNT)`, `LDFLAGS_vmlinux`, `KBUILD_CFLAGS`, `OBJCOPYFLAGS`, `LDFLAGS_piggy.o`.
- Referenced build targets or objects: `head_32.o`, `misc.o`, `piggy.o`, `vmlinux.bin`.
- Configuration gates: `CONFIG_MCOUNT`.

## Control Flow
There is no runtime control flow. Kbuild parses the variable assignments in order, merges them with configuration state, and then decides which source files or generated artifacts participate in the build.

## Dependencies
- Build-time file dependencies: `head_32.o`, `misc.o`, `piggy.o`, `vmlinux.bin`.
- Build-time config dependencies: `CONFIG_MCOUNT`.

## Integration Points
- Participates in the compressed-kernel pipeline where assembly startup, runtime helpers, and decompressor backends must agree on memory layout and calling conventions.
- Its main integration point is the build/config pipeline rather than runtime call sites.

## Risks
- A small declarative change can silently alter the build graph, leaving features unbuilt or enabling the wrong board/controller combination.
- Because these files gate low-level code, configuration drift often surfaces only as missing symbols or non-booting hardware images.

## Test/Build Signals
- Primary signal is successful Kbuild evaluation: the referenced objects should appear or disappear exactly as the selected `CONFIG_` symbols require.
- Regressions usually show up as missing-object link errors, unexpected images, or absent board support in the built kernel.
