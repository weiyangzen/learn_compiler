# Research: sources/linux/arch/riscv/boot/dts/microchip/Makefile

## Purpose
This Makefile lists the Microchip PolarFire and related board DTBs included in RISC-V boot builds.

## Important APIs/data structures
It defines nine `dtb-$(CONFIG_ARCH_MICROCHIP)` targets, covering BeagleV Fire, Icicle Kit variants, PolarBerry, SEV Kit, TySOM-M, and PIC64GX Curiosity Kit.

## Control flow
Each DTB becomes part of the build when `CONFIG_ARCH_MICROCHIP` is enabled.

## Dependencies
It depends on the Microchip platform symbol and the presence of the listed DTS sources.

## Integration points
The file operationalizes the Microchip SoC selection in `Kconfig.socs` by turning it into concrete boot DTB outputs.

## Risks
Board-list maintenance is the main risk. Since several similar board names are listed, copy/paste mistakes can be hard to notice without DT build coverage.

## Test/build signals
Useful signals are successful builds of each Microchip DTB and confirmation that disabling `ARCH_MICROCHIP` removes them from the output set.
