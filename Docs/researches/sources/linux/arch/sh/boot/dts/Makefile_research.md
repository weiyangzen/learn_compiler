# Research: sources/linux/arch/sh/boot/dts/Makefile

## Purpose
Build-script fragment for `sources/linux/arch/sh/boot/dts/Makefile` that selects which SuperH board or boot objects are compiled, and therefore controls which low-level support files enter the final image.

## Important APIs/Data Structures
- Build variables: `obj-$(CONFIG_BUILTIN_DTB)`.
- Referenced build targets or objects: `.dtb.o`.
- Configuration gates: `CONFIG_BUILTIN_DTB`, `CONFIG_BUILTIN_DTB_NAME`.

## Control Flow
There is no runtime control flow. Kbuild parses the variable assignments in order, merges them with configuration state, and then decides which source files or generated artifacts participate in the build.

## Dependencies
- Build-time file dependencies: `.dtb.o`.
- Build-time config dependencies: `CONFIG_BUILTIN_DTB`, `CONFIG_BUILTIN_DTB_NAME`.

## Integration Points
- Its main integration point is the build/config pipeline rather than runtime call sites.

## Risks
- A small declarative change can silently alter the build graph, leaving features unbuilt or enabling the wrong board/controller combination.
- Because these files gate low-level code, configuration drift often surfaces only as missing symbols or non-booting hardware images.

## Test/Build Signals
- Primary signal is successful Kbuild evaluation: the referenced objects should appear or disappear exactly as the selected `CONFIG_` symbols require.
- Regressions usually show up as missing-object link errors, unexpected images, or absent board support in the built kernel.
