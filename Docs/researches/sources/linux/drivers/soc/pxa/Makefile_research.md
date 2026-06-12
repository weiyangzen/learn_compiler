# Research: sources/linux/drivers/soc/pxa/Makefile

## Purpose
This Makefile maps PXA and MMP platform configuration symbols to the multi-function pin and SSP support objects.

## Important APIs/Data Structures
The rules build `mfp.o` for `CONFIG_PXA3xx` and `CONFIG_ARCH_MMP`, and build `ssp.o` for `CONFIG_PXA_SSP`.

## Control Flow
Kbuild includes `mfp.o` when either supported architecture family is enabled. It includes `ssp.o` according to the tristate `PXA_SSP` symbol.

## Dependencies
Dependencies are provided by architecture Kconfig selections and the C files' includes. This Makefile does not set custom compiler flags or composite object lists.

## Integration Points
The build rules expose board-support helper APIs from `mfp.c` and SSP port discovery/request APIs from `ssp.c` to the rest of the kernel.

## Risks
`mfp.o` appears in two `obj-*` lines, so Kbuild behavior must avoid duplicate linkage if both symbols are enabled in an unusual configuration. The normal architecture matrix likely prevents that overlap.

## Test/Build Signals
Targeted builds should check `CONFIG_PXA3xx`, `CONFIG_ARCH_MMP`, and `CONFIG_PXA_SSP` combinations and confirm that `mfp.o` and `ssp.o` appear exactly as expected.
