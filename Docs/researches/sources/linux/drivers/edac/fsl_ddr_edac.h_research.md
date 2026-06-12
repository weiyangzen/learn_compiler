# Research: sources/linux/drivers/edac/fsl_ddr_edac.h

## Purpose
This header defines the register map, bit masks, logging macro, private-data layout, and public probe/remove entry points for the Freescale DDR EDAC driver. It captures the hardware contract that `fsl_ddr_edac.c` implements.

## Important APIs/Data Structures
- `fsl_mc_printk(...)`: wraps `edac_mc_chipset_printk` with the `FSL_DDR` chipset tag.
- Register offsets for control, capture, injection, and interrupt/error state such as `FSL_MC_ERR_DETECT`, `FSL_MC_CAPTURE_ADDRESS`, and i.MX9-specific injection offsets.
- Bit masks for SDRAM configuration and error bits, including ECC enable, bus width, error types, and interrupt enables.
- `TYPE_IMX9`: flag distinguishing the i.MX9 controller layout.
- `struct fsl_mc_pdata`: per-controller software state shared across probe, runtime checking, and cleanup.
- Public hooks: `fsl_mc_err_probe()` and `fsl_mc_err_remove()`.

## Control Flow
The header itself has no runtime flow. It supports control flow in the C file by:
- Defining how offsets are interpreted for normal versus i.MX9 controllers.
- Defining which `ERR_DETECT` and `ERR_INT_EN` bits should drive CE/UE handling.
- Providing the saved-state fields that probe/remove use to restore controller configuration.

## Dependencies
- Indirectly depends on EDAC core logging and platform-device types.
- Uses Linux integer and MMIO-related types through included downstream headers.

## Integration Points
- Included by `fsl_ddr_edac.c` as the authoritative register description.
- Exposes probe/remove so board or wrapper code can bind the driver from platform infrastructure.
- Couples SoC-specific hardware knowledge to the generic EDAC MC framework.

## Risks
- Hardware constants are dense and variant-sensitive; a wrong offset or bit definition would produce silent misreporting.
- `struct fsl_mc_pdata` mixes persistent hardware state with runtime resources, so future extensions must preserve cleanup semantics.
- The header encodes both classic Freescale and i.MX9 behavior, which increases the chance of regression when adding variants.

## Test/Build Signals
- Presence of `TYPE_IMX9` and split register spaces signals active multi-SoC support.
- Debug/injection register definitions align with optional `CONFIG_EDAC_DEBUG` functionality in the C file.
- Validation is mainly compile-time plus runtime correctness of MMIO access and error reporting.
