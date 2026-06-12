# Research: sources/linux/arch/riscv/boot/dts/starfive/Makefile

## Purpose
This file enumerates StarFive board DTBs and enables overlay-support flags for selected boards during device-tree compilation.

## Important APIs/data structures
It sets `DTC_FLAGS_* := -@` for four boards, enabling symbol generation needed for overlays, and conditionally lists DTBs for JH7100 and JH7110 based boards under `CONFIG_ARCH_STARFIVE`.

## Control flow
Kbuild includes the DTBs when `ARCH_STARFIVE` is enabled. The extra `DTC_FLAGS_*` entries alter only the compilation behavior of the named boards.

## Dependencies
It depends on `CONFIG_ARCH_STARFIVE`, the listed DTS files, and dtc’s handling of the `-@` flag.

## Integration points
The file connects StarFive platform enablement to both DTB outputs and overlay-capable DT compilation for boards that need it.

## Risks
The overlay flag is easy to overlook; removing it can break overlay use cases without affecting basic DTB builds. The large board list also increases the chance of stale filenames.

## Test/build signals
Signals are successful DTB builds for all listed boards and expected overlay metadata in the boards compiled with `-@`.
