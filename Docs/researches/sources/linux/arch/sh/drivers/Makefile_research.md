# Research: sources/linux/arch/sh/drivers/Makefile

## Purpose
Build-script fragment for `sources/linux/arch/sh/drivers/Makefile` that selects which SuperH board or boot objects are compiled, and therefore controls which low-level support files enter the final image.

## Important APIs/Data Structures
- Build variables: `obj-y`, `obj-$(CONFIG_PCI)`, `obj-$(CONFIG_PUSH_SWITCH)`, `obj-$(CONFIG_HEARTBEAT)`.
- Referenced build targets or objects: `platform_early.o`, `push-switch.o`, `heartbeat.o`.
- Configuration gates: `CONFIG_PCI`, `CONFIG_PUSH_SWITCH`, `CONFIG_HEARTBEAT`.

## Control Flow
There is no runtime control flow. Kbuild parses the variable assignments in order, merges them with configuration state, and then decides which source files or generated artifacts participate in the build.

## Dependencies
- Build-time file dependencies: `platform_early.o`, `push-switch.o`, `heartbeat.o`.
- Build-time config dependencies: `CONFIG_PCI`, `CONFIG_PUSH_SWITCH`, `CONFIG_HEARTBEAT`.

## Integration Points
- Its main integration point is the build/config pipeline rather than runtime call sites.

## Risks
- A small declarative change can silently alter the build graph, leaving features unbuilt or enabling the wrong board/controller combination.
- Because these files gate low-level code, configuration drift often surfaces only as missing symbols or non-booting hardware images.

## Test/Build Signals
- Primary signal is successful Kbuild evaluation: the referenced objects should appear or disappear exactly as the selected `CONFIG_` symbols require.
- Regressions usually show up as missing-object link errors, unexpected images, or absent board support in the built kernel.
