# Research: sources/linux/arch/arm/mach-socfpga/Makefile

## Purpose
This Makefile is the build map for the SoCFPGA machine directory. It selects the core machine descriptor, optional SMP support, optional suspend code, and optional EDAC/ECC initialization helpers according to configuration.

## Important APIs/Data Structures
Its important build-time data are `obj-y := socfpga.o`, `obj-$(CONFIG_SMP) += headsmp.o platsmp.o`, `obj-$(CONFIG_SOCFPGA_SUSPEND) += pm.o self-refresh.o`, and the EDAC-controlled `l2_cache.o` and `ocram.o`. Those lines define the directory’s feature composition.

## Control Flow
Control flow is build-time only: `socfpga.o` is always present for machine registration, while SMP, suspend, and ECC helpers are linked only if the corresponding symbols are enabled. This keeps machine support modular around SoCFPGA family features.

## Dependencies
It depends on the Kconfig symbols from `Kconfig` and on the source files exposing the expected init hooks and assembly symbols. The suspend pairing of `pm.o` and `self-refresh.o` is especially important because the C file references the assembly routine size symbol.

## Integration Points
This file is the build-level integration point for all SoCFPGA code in the subset. It ties DT machine registration, secondary CPU boot, suspend-to-RAM, and ECC enablement into one coherent image.

## Risks
Omitting one half of a coupled feature, especially suspend C plus assembly support, would cause link or runtime failures. Build composition errors can also be subtle when EDAC support changes which initialization helpers are expected at boot.

## Test/Build Signals
The key signal is successful compilation and linking under each feature combination. Runtime validation is that kernels include the expected SMP, suspend, and ECC behavior based on configuration.
