# Research: sources/linux/arch/riscv/boot/dts/andes/Makefile

## Purpose
This file declares the Andes RISC-V DTB list for the boot tree.

## Important APIs/data structures
It contributes a single conditional target: `qilai-voyager.dtb` under `CONFIG_ARCH_ANDES`.

## Control flow
Kbuild includes the DTB only when the Andes SoC symbol is enabled.

## Dependencies
It depends on `CONFIG_ARCH_ANDES` and the matching DTS source.

## Integration points
It connects the Andes platform Kconfig selection to the DTB emitted by the boot DTS build.

## Risks
Because there is only one target, any rename drift between Makefile and DTS source will immediately break Andes DT output.

## Test/build signals
Expected signal: `qilai-voyager.dtb` appears in DT builds for Andes configurations.
