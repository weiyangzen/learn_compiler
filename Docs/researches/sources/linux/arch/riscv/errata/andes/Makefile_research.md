# Research: sources/linux/arch/riscv/errata/andes/Makefile

## Purpose
This Makefile defines how the Andes errata object is built, especially when early alternative patching is enabled.

## Important APIs/data structures
It conditionally sets `CFLAGS_errata.o := -mcmodel=medany` under `CONFIG_RISCV_ALTERNATIVE_EARLY` and always includes `errata.o`.

## Control flow
At build time it optionally overrides the code model for the single compilation unit, then adds that object to the subdirectory build.

## Dependencies
It depends on `CONFIG_RISCV_ALTERNATIVE_EARLY` and on the local `errata.c`.

## Integration points
This file applies the top-level errata build policy to the Andes-specific implementation file.

## Risks
If the code-model override is omitted for early patching cases, addressability assumptions during early boot may be wrong.

## Test/build signals
Signals are successful Andes errata builds in both normal and early-alternative configurations.
