# Research: sources/linux/arch/riscv/boot/dts/sophgo/Makefile

## Purpose
This Makefile enumerates Sophgo board DTBs for the RISC-V boot tree.

## Important APIs/data structures
It conditionally lists seven DTBs under `CONFIG_ARCH_SOPHGO`, spanning CV18xx, SG2002, SG2042, and SG2044 based boards.

## Control flow
The DTBs are included in the build only when the Sophgo platform symbol is enabled.

## Dependencies
It depends on `CONFIG_ARCH_SOPHGO` and the corresponding DTS sources. The associated binding headers in the same directory provide constants those DTS files can include.

## Integration points
It is the board-output companion to Sophgo platform enablement in `Kconfig.socs`.

## Risks
This list spans multiple SoC generations, so naming and coverage drift are the main maintenance risks.

## Test/build signals
Expected signal: all seven Sophgo DTBs build successfully under a Sophgo-enabled configuration.
