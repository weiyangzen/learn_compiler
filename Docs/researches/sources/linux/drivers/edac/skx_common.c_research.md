# Research: sources/linux/drivers/edac/skx_common.c

## Purpose
`skx_common.c` is the shared EDAC support library used by both Skylake (`skx_edac`) and later Intel server EDAC drivers such as `i10nm_edac`. It centralizes bus discovery, DIMM description, ADXL firmware-assisted address translation, MCE classification/formatting, EDAC registration helpers, and common teardown/debug utilities so multiple Intel server drivers can reuse one error-handling core.

## Important APIs/Data Structures
- Global shared state includes `dev_edac_list`, `skx_tolm/skx_tohm`, ADXL component maps, the active decode callback `driver_decode`, and the optional retry-log callback `skx_show_retry_rd_err_log`.
- `skx_adxl_get()/skx_adxl_put()` discover firmware translation components via `adxl_get_component_names()` and manage decode buffers.
- `skx_init_mc_mapping()`, `skx_set_mc_mapping()`, and internal `skx_get_mc_mapping()` translate physical controller IDs reported by firmware into the logical IMC indices used by EDAC.
- `skx_get_all_bus_mappings()` allocates `struct skx_dev` objects and populates the per-socket bus-number map from the platform’s configuration-agent PCI device.
- `skx_get_hi_lo()` and `skx_set_hi_lo()` manage TOLM/TOHM boundaries used by both native and ADXL decode.
- `skx_get_dimm_info()` and `skx_get_nvdimm_info()` fill EDAC `dimm_info` structures and cache DIMM topology bits back into `struct skx_channel::dimms[]`.
- `skx_register_mci()` wraps EDAC allocation and `edac_mc_add_mc()` for a single IMC.
- `skx_mce_check_error()` is the exported machine-check notifier used by the platform-specific modules.

## Control Flow
- Driver-specific probe code first calls setup helpers here: resource config via `skx_set_res_cfg()`, bus discovery via `skx_get_all_bus_mappings()`, and optional ADXL initialization via `skx_adxl_get()`.
- When a machine check arrives, `skx_mce_check_error()` filters already-handled CEC events, rejects non-memory or addressless events with `skx_error_source()`, validates the physical address, then tries native decode through `driver_decode`.
- If native decode fails and ADXL firmware data is available, `skx_adxl_decode()` calls `adxl_decode()`, interprets component IDs, finds the matching `skx_dev`, remaps the physical MC index into a logical one, and marks the result as firmware-decoded.
- Once a decode succeeds, the function selects the owning `mem_ctl_info`, prints a detailed chipset debug trail, and formats the final EDAC event through `skx_mce_output_error()`.
- `skx_mce_output_error()` derives corrected/uncorrected/fatal classification from MCA status bits, builds a location string from either ADXL components or native row/bank/rank fields, optionally appends retry-read logs through the registered callback, and reports through `edac_mc_handle_error()`.
- Teardown uses `skx_remove()` to unregister all MCs, drop PCI/MMIO/device references, unmap resources, and free every `skx_dev` node. Debug-only helpers expose a synthetic MCE trigger under EDAC debugfs.

## Dependencies
- Uses ACPI NFIT and DMI helpers for NVDIMM sizing: `nfit_get_smbios_id()`, `dmi_memdev_size()`, and `ACPI_NFIT_BUILD_DEVICE_HANDLE()`.
- Uses ADXL firmware translation APIs from `linux/adxl.h`.
- Uses NUMA/topology helpers and UV-specific logic to derive source IDs when PCI-local source IDs are insufficient.
- Depends on EDAC core allocation/reporting functions and the data structures declared in `skx_common.h`.

## Integration Points
- Platform-specific frontends register their native decode logic with `skx_set_decode()` and optionally a retry-log dumper.
- Exported helpers are intended for other Intel server EDAC drivers, not just Skylake: all key setup, DIMM parsing, MCE handling, and debug APIs are `EXPORT_SYMBOL_GPL`.
- The shared MCE notifier bridges x86 MCA events into EDAC memory-controller events.
- `skx_get_edac_list()` exposes the discovered socket/controller graph to sibling Intel EDAC code.

## Risks
- Shared global state means ordering matters: callers must set decode callbacks, TOLM/TOHM, memory mode, and resource config consistently before MCEs arrive.
- ADXL decoding depends on firmware component names matching the expected schema exactly; missing mandatory names abort setup.
- The mapping from firmware-reported physical controller indices to visible logical IMCs can fail if BIOS hides controllers without the mapping table being updated.
- `skx_mce_check_error()` drops events if both native decode and ADXL decode fail, so decode drift becomes observability loss rather than partial reporting.
- `skx_get_nvdimm_info()` may return unknown sizes when NFIT or SMBIOS data is absent, reducing DIMM inventory fidelity.

## Test/Build Signals
- Exported symbol coverage is a strong build signal: this file is meant to link cleanly into multiple EDAC modules without module-only symbol conflicts.
- `CONFIG_EDAC_DEBUG` enables `skx_setup_debug()` / `skx_teardown_debug()` and synthetic MCE injection through debugfs.
- Runtime testability comes from writing an address into the debugfs `addr` file, which creates a fake corrected MCE and runs the full decode/report path.
- Probe success is reflected by successful `edac_mc_add_mc()` and by the shared `dev_edac_list` containing populated `skx_dev` instances.
