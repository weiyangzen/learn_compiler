# Research: sources/linux/arch/riscv/errata/mips/Makefile

## Purpose
This Makefile controls the build of the MIPS-vendor errata object in the RISC-V errata tree.

## Important APIs/data structures
It conditionally applies `CFLAGS_errata.o := -mcmodel=medany` for early-alternative configurations and always builds `errata.o`.

## Control flow
Build-time only: optionally override code model, then include the single source object.

## Dependencies
It depends on `CONFIG_RISCV_ALTERNATIVE_EARLY` and the local implementation file.

## Integration points
It propagates early-boot errata build constraints from the top-level errata Makefile into the MIPS-specific code.

## Risks
As with other early errata Makefiles, the risk is mainly incorrect addressing behavior if the medany override is removed in early patching scenarios.

## Test/build signals
Successful compilation and linkage of the MIPS errata object are the relevant signals.
