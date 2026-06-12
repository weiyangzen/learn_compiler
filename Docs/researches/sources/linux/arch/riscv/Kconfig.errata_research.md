# Research: sources/linux/arch/riscv/Kconfig.errata

## Purpose
This menu defines the selectable CPU errata workarounds for RISC-V platforms, grouped by vendor and then by specific workaround.

## Important APIs/data structures
Top-level booleans include `ERRATA_ANDES`, `ERRATA_MIPS`, `ERRATA_SIFIVE`, and `ERRATA_THEAD`. Sub-options such as `ERRATA_ANDES_CMO`, `ERRATA_MIPS_P8700_PAUSE_OPCODE`, `ERRATA_SIFIVE_CIP_453`, `ERRATA_SIFIVE_CIP_1200`, and multiple T-Head errata encode the actual workaround policy. Several options also `select` helper capabilities like `RISCV_DMA_NONCOHERENT`, `RISCV_ALTERNATIVE_EARLY`, or nonstandard cache-op support.

## Control flow
Kconfig dependencies gate each erratum by architecture width, MMU state, platform type, or alternative-patching support. Enabling a vendor umbrella symbol unlocks the vendor-specific workarounds beneath it.

## Dependencies
This file depends on symbols defined elsewhere, especially `RISCV_ALTERNATIVE`, `RISCV_SBI`, SoC symbols like `ARCH_R9A07G043`, `ARCH_STARFIVE`, and features such as `RISCV_PMU_SBI` and `RISCV_ISA_XTHEADVECTOR`.

## Integration points
Vendor errata code under `arch/riscv/errata/` uses these symbols to decide which objects to build and which runtime probe logic to enable. The top-level `Kconfig` sources this file to make errata part of normal platform configuration.

## Risks
Incorrect dependencies can enable dangerous workaround code on unaffected CPUs or, worse, suppress required fixes. The `select` chains also have side effects on DMA/cache behavior that extend beyond the errata directory.

## Test/build signals
Expected signals are correct menu visibility per SoC/CPU family, correct object selection in `arch/riscv/errata/`, and runtime behavior where alternative patching only activates on affected hardware.
