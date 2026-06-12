# Research: sources/linux/drivers/edac/loongson_edac.c

## Purpose
`loongson_edac.c` is a small ACPI/platform EDAC driver for a Loongson memory controller. It registers a single-channel/single-slot memory controller, periodically reads a cumulative ECC count register, and converts deltas in that count into corrected EDAC events.

## Important APIs/data structures
- `struct loongson_edac_pvt`: stores the mapped ECC base pointer and the last seen corrected-error count.
- `read_ecc()`: reads `ECC_CS_COUNT_REG`, sums four chip-select byte counters, and returns the aggregate corrected-error count.
- `edac_check()`: computes the delta from the last reading and emits a corrected EDAC event if the count increased.
- `dimm_config_init()`: creates a synthetic DIMM description for the single supported slot.
- `edac_probe()`: maps the platform resource, allocates the EDAC controller, initializes private state and DIMM metadata, and registers with EDAC.

## Control flow
The module registers as a platform driver bound through the ACPI HID `LOON0010`. When a device is matched, `edac_probe()` maps resource 0 with `devm_platform_ioremap_resource()`, creates a two-layer EDAC topology with one channel and one slot, and allocates private storage for `struct loongson_edac_pvt`.

The probe fills out generic EDAC controller metadata, installs `edac_check()` as the polling callback, initializes `last_ce_count` from hardware, and synthesizes a DIMM entry. `dimm_config_init()` sets an effectively unknown size (`size = -1`, then `MiB_TO_PAGES(size)`) but still provides a label and grain size. After `edac_mc_add_mc()` succeeds, the driver forces `edac_op_state` to polling.

Runtime polling reads the cumulative counter, computes the positive delta since the last sample, and reports that delta as a corrected event with minimal location information. Removal unregisters the EDAC controller and frees it.

## Dependencies
- ACPI/platform bus matching.
- MMIO reads through `readq()`.
- EDAC core allocation, registration, and corrected-event reporting.
- `edac_module.h` for EDAC common definitions.

## Integration points
- ACPI match table `LOON0010`.
- Uses `module_platform_driver()` instead of PCI or OF probing.
- Integrates only with the polling side of EDAC; there is no interrupt or MCE path.

## Risks
- The ECC register is cumulative and non-clearable, so correctness depends on stable delta tracking in `last_ce_count`.
- The synthetic DIMM sizing path intentionally uses an invalid placeholder size, which means topology information is not reliable for capacity reporting.
- Negative or wrapped counters are silently ignored because only positive deltas emit errors.

## Test/build signals
- Build signals: platform driver, ACPI, EDAC, and 64-bit MMIO read support are required.
- Probe-time signals: failure points are resource mapping and `edac_mc_add_mc()`.
- Runtime signals: only corrected events are reported, and only as count deltas with generic `"error"` labels.
- Useful regressions include repeated polling with non-zero counter growth, wraparound behavior, and ACPI-match probe/remove lifecycle.
