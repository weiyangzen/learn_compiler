# Research: sources/linux/arch/riscv/boot/dts/anlogic/Makefile

## Purpose
This file lists the Anlogic DTB to build for RISC-V boot images.

## Important APIs/data structures
It contributes `dr1v90-mlkpai-fs01.dtb` behind `CONFIG_ARCH_ANLOGIC`.

## Control flow
The DTB is built only when the Anlogic platform symbol is enabled.

## Dependencies
It depends on `CONFIG_ARCH_ANLOGIC` and on the underlying DTS file.

## Integration points
It is the DT artifact hook for the Anlogic entry defined in `Kconfig.socs`.

## Risks
Minimal logic means minimal protection: a bad filename or symbol mismatch fully disables Anlogic DTB generation.

## Test/build signals
Successful DTB generation for `dr1v90-mlkpai-fs01.dtb` is the key signal.
