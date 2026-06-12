# Research: sources/linux/arch/riscv/boot/dts/sifive/Makefile

## Purpose
This Makefile lists the SiFive reference board DTBs for RISC-V boot builds.

## Important APIs/data structures
It conditionally adds two DTBs under `CONFIG_ARCH_SIFIVE`: `hifive-unleashed-a00.dtb` and `hifive-unmatched-a00.dtb`.

## Control flow
Kbuild builds both DTBs when the SiFive platform option is enabled.

## Dependencies
It depends on `CONFIG_ARCH_SIFIVE` and the named DTS files.

## Integration points
It is the DTB output layer for the SiFive platform Kconfig entry and works alongside the SiFive errata logic elsewhere in the architecture tree.

## Risks
The file is simple; the main failure modes are stale board naming and accidental omission as hardware support evolves.

## Test/build signals
Signals are the presence of both HiFive DTBs in SiFive-enabled builds.
