# Research: sources/linux/drivers/edac/fsl_ddr_edac.c

## Purpose
This driver implements EDAC support for Freescale/NXP DDR memory controllers across several PowerPC and ARM SoCs. It maps controller registers, detects ECC capability, decodes captured ECC state, reports correctable and uncorrectable memory events to EDAC core, and optionally supports interrupt-driven reporting and debug-time error injection.

## Important APIs/Data Structures
- `struct fsl_mc_pdata` from `fsl_ddr_edac.h`: private controller state including MMIO bases, IRQ, endianness, saved register values, and SoC flags.
- Register access helpers: `ddr_reg_addr()`, `ddr_in32()`, `ddr_out32()`.
- ECC decode helpers: `calculate_ecc()`, `syndrome_from_bit()`, `sbe_ecc_decode()`.
- Runtime handlers: `fsl_mc_check()`, `fsl_mc_isr()`, `fsl_ddr_init_csrows()`, `fsl_mc_err_probe()`, `fsl_mc_err_remove()`.
- Debug-only sysfs injection attributes: `inject_data_hi`, `inject_data_lo`, `inject_ctrl`.

## Control Flow
Probe allocates an EDAC memory-controller object, maps register resources from device tree, detects SoC-specific layout such as i.MX9's injection window, and verifies ECC is actually enabled. It then fills EDAC capabilities, optionally installs `fsl_mc_check()` for poll mode, initializes csrows from chip-select bounds, clears and unmasks hardware error state, registers the controller with EDAC, and, in interrupt mode, requests the platform IRQ and sets the single-bit threshold to one event per interrupt. Runtime error handling reads `ERR_DETECT`; if ECC bits are set, `fsl_mc_check()` decodes syndrome, captured data, address, and PFN, maps the PFN back to a csrow, reports CE/UE through `edac_mc_handle_error()`, and clears the hardware status.

## Dependencies
- Platform-device, OF address/resource APIs, MMIO access, interrupt handling, and EDAC core.
- Internal EDAC core declarations from `edac_module.h`.
- Register layout/constants in `fsl_ddr_edac.h`.

## Integration Points
- Integrates with the generic EDAC MC core via `edac_mc_alloc()` and `edac_mc_add_mc_with_groups()`.
- Uses device-tree match data to distinguish controller variants.
- Debug sysfs attributes extend the standard EDAC MC sysfs object.

## Risks
- Register endianness and variant-specific address translation are easy failure points.
- The single-bit decode path only explicitly supports 64-bit buses; 32-bit support is marked TODO.
- Probe saves and restores controller policy registers, so mismatched cleanup could alter firmware expectations.

## Test/Build Signals
- `CONFIG_EDAC_DEBUG` adds injection attributes, giving a built-in manual test hook.
- Poll versus interrupt behavior depends on global `edac_op_state`.
- Successful build requires platform/OF support plus the companion header definitions; no standalone tests are included.
