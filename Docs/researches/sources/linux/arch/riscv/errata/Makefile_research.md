# Research: sources/linux/arch/riscv/errata/Makefile

## Purpose
This Makefile sets special compilation policy for the RISC-V errata subsystem and selects vendor errata subdirectories.

## Important APIs/data structures
It conditionally forces `-fno-pie -mcmodel=medany` for relocatable kernels, disables fortify instrumentation for early alternative patching builds, and conditionally includes the `andes/`, `mips/`, `sifive/`, and `thead/` subdirectories based on errata Kconfig symbols.

## Control flow
Build-time conditionals apply flag adjustments before descending into the enabled vendor errata directories.

## Dependencies
It depends on `CONFIG_RELOCATABLE`, `CONFIG_RISCV_ALTERNATIVE_EARLY`, `CONFIG_FORTIFY_SOURCE`, and the four vendor errata symbols from `Kconfig.errata`.

## Integration points
This file is the build-policy hub for all RISC-V errata code. It coordinates with architecture relocation rules and with alternative patching behavior used during early boot.

## Risks
The medany/no-PIE policy is there for a reason: early boot errata parsing cannot assume a GOT exists. Accidentally removing or weakening these flags could break boot-time patching in relocatable kernels.

## Test/build signals
Signals include clean errata builds for relocatable and early-alternative configurations and successful boot on systems that require early errata handling.
