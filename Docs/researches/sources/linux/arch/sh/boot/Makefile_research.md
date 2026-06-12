# Research: sources/linux/arch/sh/boot/Makefile

## Purpose
Build-script fragment for `sources/linux/arch/sh/boot/Makefile` that selects which SuperH board or boot objects are compiled, and therefore controls which low-level support files enter the final image.

## Important APIs/Data Structures
- Build variables: `CONFIG_PAGE_OFFSET`, `CONFIG_MEMORY_START`, `CONFIG_BOOT_LINK_OFFSET`, `CONFIG_ZERO_PAGE_OFFSET`, `CONFIG_ENTRY_OFFSET`, `CONFIG_PHYSICAL_START`, `suffix_y`, `suffix_$(CONFIG_KERNEL_GZIP)`, ....
- Configuration gates: `CONFIG_PAGE_OFFSET`, `CONFIG_MEMORY_START`, `CONFIG_BOOT_LINK_OFFSET`, `CONFIG_ZERO_PAGE_OFFSET`, `CONFIG_ENTRY_OFFSET`, `CONFIG_PHYSICAL_START`, `CONFIG_KERNEL_GZIP`, `CONFIG_KERNEL_BZIP2`, ....

## Control Flow
There is no runtime control flow. Kbuild parses the variable assignments in order, merges them with configuration state, and then decides which source files or generated artifacts participate in the build.

## Dependencies
- Build-time config dependencies: `CONFIG_PAGE_OFFSET`, `CONFIG_MEMORY_START`, `CONFIG_BOOT_LINK_OFFSET`, `CONFIG_ZERO_PAGE_OFFSET`, `CONFIG_ENTRY_OFFSET`, `CONFIG_PHYSICAL_START`, `CONFIG_KERNEL_GZIP`, `CONFIG_KERNEL_BZIP2`, ....

## Integration Points
- Its main integration point is the build/config pipeline rather than runtime call sites.

## Risks
- A small declarative change can silently alter the build graph, leaving features unbuilt or enabling the wrong board/controller combination.
- Because these files gate low-level code, configuration drift often surfaces only as missing symbols or non-booting hardware images.

## Test/Build Signals
- Primary signal is successful Kbuild evaluation: the referenced objects should appear or disappear exactly as the selected `CONFIG_` symbols require.
- Regressions usually show up as missing-object link errors, unexpected images, or absent board support in the built kernel.
