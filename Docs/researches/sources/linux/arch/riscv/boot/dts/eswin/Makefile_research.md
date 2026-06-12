# Research: sources/linux/arch/riscv/boot/dts/eswin/Makefile

## Purpose
This file declares the ESWIN DTB output for the boot tree.

## Important APIs/data structures
It adds `eic7700-hifive-premier-p550.dtb` when `CONFIG_ARCH_ESWIN` is enabled.

## Control flow
The single DTB is conditionally built by Kbuild based on the ESWIN SoC symbol.

## Dependencies
It depends on `CONFIG_ARCH_ESWIN` and the matching DTS file.

## Integration points
It is the DTB selection point for the ESWIN platform entry in `Kconfig.socs`.

## Risks
Low complexity, but a filename drift would eliminate the only ESWIN boot DT artifact.

## Test/build signals
The signal is successful DTB output for ESWIN-enabled builds.
