# Research: sources/linux/arch/riscv/boot/dts/allwinner/Makefile

## Purpose
This Makefile enumerates the Allwinner D1/D1s DTBs that should be built when `CONFIG_ARCH_SUNXI` is enabled.

## Important APIs/data structures
It defines ten `dtb-$(CONFIG_ARCH_SUNXI)` entries covering ClockworkPi, DevTerm, Nezha, multiple Lichee RV variants, and MangoPi boards.

## Control flow
When `CONFIG_ARCH_SUNXI=y`, Kbuild expands the DTB list and builds each named `.dtb`. Otherwise the file contributes nothing.

## Dependencies
It depends on the `ARCH_SUNXI` Kconfig symbol and the existence of the corresponding DTS files in the directory.

## Integration points
This is the board-selection bridge between the Sunxi platform option in `Kconfig.socs` and the actual DTB artifacts shipped from the boot tree.

## Risks
The file is straightforward, but a wrong filename or stale board list causes missing DTBs or build failures. There is no extra validation here beyond Kbuild discovering the file paths.

## Test/build signals
The signal is successful DTB generation for each listed board when `ARCH_SUNXI` is enabled.
