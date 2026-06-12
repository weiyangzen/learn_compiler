# Research: sources/linux/arch/riscv/boot/dts/spacemit/Makefile

## Purpose
This Makefile lists SpacemiT board DTBs for the RISC-V boot build.

## Important APIs/data structures
It adds six `dtb-$(CONFIG_ARCH_SPACEMIT)` entries, including K1 and K3 based boards such as Banana Pi F3, Milk-V Jupiter, MusePi Pro, and Orange Pi variants.

## Control flow
The DTBs are built only when `CONFIG_ARCH_SPACEMIT` is enabled.

## Dependencies
It depends on the SpacemiT platform symbol and the listed DTS files.

## Integration points
This is the DTB-emission side of the SpacemiT SoC option selected in `Kconfig.socs`.

## Risks
Board-list drift is the primary maintenance risk. Otherwise the file is a simple declarative mapping.

## Test/build signals
The main signal is successful generation of the listed SpacemiT DTBs.
