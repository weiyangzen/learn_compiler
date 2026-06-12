# Research: sources/linux/arch/riscv/Kconfig.vendor

## Purpose
This file defines vendor-extension policy toggles for RISC-V ISA extensions that are outside the standard extension set.

## Important APIs/data structures
`RISCV_ISA_VENDOR_EXT` is the umbrella boolean. Vendor-specific toggles include `RISCV_ISA_VENDOR_EXT_ANDES`, `RISCV_ISA_VENDOR_EXT_MIPS`, `RISCV_ISA_VENDOR_EXT_SIFIVE`, and `RISCV_ISA_VENDOR_EXT_THEAD`. The T-Head menu also defines `RISCV_ISA_XTHEADVECTOR`, which depends on both vendor support and the standard vector/FPU options.

## Control flow
Each vendor menu is independent and defaults to enabled. Selecting any vendor entry also selects the umbrella `RISCV_ISA_VENDOR_EXT`, which lets runtime probing and reporting know vendor-specific extension handling is active.

## Dependencies
The file depends on the core architecture Kconfig for vector and floating-point symbols, and on whatever runtime probing code later consumes these booleans.

## Integration points
Vendor-extension detection and reporting code uses these toggles to decide whether probed vendor extensions should be honored. Errata and optimization code can also depend on symbols such as `RISCV_ISA_XTHEADVECTOR`.

## Risks
Disabling vendor-extension support can intentionally suppress hardware capabilities, which may be surprising if downstream code expects automatic probing. Conversely, exposing a vendor feature without the right dependency chain can build unsupported code paths.

## Test/build signals
Signals are visible configuration menus, correct runtime reporting of vendor extensions, and clean gating of vendor-dependent code such as T-Head vector errata handling.
