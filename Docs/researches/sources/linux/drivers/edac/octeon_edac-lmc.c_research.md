# Research: sources/linux/drivers/edac/octeon_edac-lmc.c

## Purpose
- Implements EDAC monitoring for Cavium Octeon DRAM memory controllers (LMC).
- Supports both earlier Octeon1+ controllers and later Octeon II controllers, and exposes sysfs knobs for synthetic error reporting and address-field injection.

## Important APIs/Data Structures
- `struct octeon_lmc_pvt`: stores injection enable/type and synthetic DIMM/rank/bank/row/column fields.
- `octeon_lmc_edac_poll()` and `octeon_lmc_edac_poll_o2()`: polling handlers for the two hardware generations.
- `TEMPLATE_SHOW` / `TEMPLATE_STORE` macros: generate most of the sysfs accessors for injection state.
- `octeon_dev_attrs` / `ATTRIBUTE_GROUPS(octeon_dev)`: publish `inject`, `error_type`, `dimm`, `rank`, `bank`, `row`, and `col`.

## Control Flow
- Probe calls `opstate_init()` and allocates a one-channel `mem_ctl_info`.
- On Octeon1+:
  - Probe checks `CVMX_LMCX_MEM_CFG0(0).ecc_ena` and exits quietly if ECC is off.
  - It sets `edac_check = octeon_lmc_edac_poll`, registers the controller with the sysfs attribute group, and disables hardware interrupt enables because the driver polls.
- On Octeon II:
  - Probe checks `CVMX_LMCX_CONFIG(0).ecc_ena`, allocates the controller, sets `edac_check = octeon_lmc_edac_poll_o2`, registers it with the same attribute group, and clears interrupt-enable bits for polling.
- Runtime polling reads either `MEM_CFG0` or `LMCX_INT`, extracts failing-address fields from `LMCX_FADR`, and reports CE or UE through `edac_mc_handle_error()`.
- If `pvt->inject` is set in the Octeon II path, the poller fabricates status bits and address fields from sysfs state instead of hardware CSRs, then clears the inject flag after reporting.
- Remove unregisters the memory controller and frees the EDAC object.

## Dependencies
- Uses Octeon CSR definitions from `<asm/octeon/octeon.h>` and `<asm/octeon/cvmx-lmcx-defs.h>`.
- Depends on the EDAC memory-controller core and the generic device-attribute/sysfs framework.

## Integration Points
- Exposes platform driver `"octeon_lmc_edac"`.
- Integrates with EDAC MC registration using `edac_mc_add_mc_with_groups()` so the injection controls live alongside the memory-controller sysfs object.
- The private injection state provides a lightweight test hook without separate debugfs code.

## Risks
- Error reports pass placeholder address fields (`page`, `offset`, `syndrome` all zero) and preserve the interesting topology only in the message string.
- Sysfs stores accept numeric input with minimal validation; synthetic location fields can be set to values not representable by real hardware.
- The Octeon II probe uses a `cvmx_lmcx_int_en` union but reads from `CVMX_LMCX_MEM_CFG0(mc)`, so the disable path relies on overlapping bit layout assumptions.

## Test/Build Signals
- Built-in sysfs injection knobs are the main explicit validation mechanism.
- Probe logs `Disabled (ECC not enabled)` rather than failing hard when ECC is off, which is a useful deployment signal.
- Successful registration depends on `edac_mc_add_mc_with_groups()` rather than plain MC registration, so sysfs-group creation is part of the health check.
