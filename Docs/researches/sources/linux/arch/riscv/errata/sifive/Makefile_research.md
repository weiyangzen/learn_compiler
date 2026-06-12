# Research: sources/linux/arch/riscv/errata/sifive/Makefile

## Purpose
This Makefile defines the object composition of the SiFive errata support.

## Important APIs/data structures
It always builds `errata.o` and conditionally adds `errata_cip_453.o` when `CONFIG_ERRATA_SIFIVE_CIP_453` is enabled.

## Control flow
Kbuild links the assembly trap-handler helper only for CIP-453-enabled configurations while always compiling the generic SiFive errata dispatcher.

## Dependencies
It depends on the SiFive errata Kconfig symbols and on the corresponding local source files.

## Integration points
This file ties together the generic SiFive errata callback and the separate assembly trap workaround object.

## Risks
If the conditional object list drifts from the C dispatcher’s expectations, the kernel may build the control logic without the actual workaround code or vice versa.

## Test/build signals
Signals are correct object inclusion based on configuration and successful link resolution for any references to the CIP-453 trap helpers.
