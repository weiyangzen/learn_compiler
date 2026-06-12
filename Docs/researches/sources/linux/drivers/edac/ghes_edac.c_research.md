# Research: sources/linux/drivers/edac/ghes_edac.c

## Purpose
This driver bridges firmware-first ACPI GHES memory error records into the Linux EDAC memory-controller reporting model. It synthesizes a logical EDAC controller from SMBIOS/DMI DIMM inventory, subscribes to the GHES report chain, and converts CPER memory error records into `edac_raw_mc_handle_error()` reports.

## Important APIs/Data Structures
- `struct ghes_pvt`: holds the synthetic `mem_ctl_info` plus reusable message buffers.
- `struct ghes_hw_desc`: cached hardware description built from DMI DIMM entries.
- `struct memdev_dmi_entry`: packed SMBIOS type-17 layout used for DIMM enumeration.
- DIMM helpers: `find_dimm_by_handle()`, `dimm_setup_label()`, `assign_dmi_dimm_info()`, `enumerate_dimms()`, `ghes_scan_system()`.
- Reporting path: `ghes_edac_report_mem_error()`.
- Registration lifecycle: `ghes_edac_register()`, `ghes_edac_unregister()`, `ghes_edac_init()`, `ghes_edac_exit()`.

## Control Flow
On module init, the driver gets the GHES device list and registers once per GHES device. Registration is serialized by `ghes_reg_mutex`; the first successful registration scans SMBIOS for DIMM sockets, allocates a synthetic `mem_ctl_info`, copies discovered DIMM metadata, publishes it via `edac_mc_add_mc()`, stores `ghes_pvt`, and hooks `ghes_edac_mem_err_nb` into the GHES report chain. At runtime, GHES delivers memory CPER records to `ghes_edac_report_mem_error()`, which locks `ghes_lock`, clears a reusable raw-error descriptor, maps severity, extracts physical address, grain, location, module handle, and human-readable strings, then hands the populated descriptor to `edac_raw_mc_handle_error()`. Unregister tears down the notifier, removes the synthetic MC, and resets cached scan state.

## Dependencies
- ACPI GHES/APEI, CPER parsing helpers, DMI enumeration, notifier chains, and EDAC raw error reporting.
- Internal EDAC declarations from `edac_module.h`.

## Integration Points
- Integrates firmware-first RAS with the EDAC userspace model.
- Uses SMBIOS labels and handles to map firmware memory handles back to EDAC DIMM labels.
- Relies on GHES infrastructure to defer processing out of NMI context.

## Risks
- The implementation assumes GHES callbacks are not in NMI; the code warns if that changes.
- DIMM labeling depends on firmware quality; bad SMBIOS data produces fake or low-fidelity topology.
- Global singleton state (`ghes_pvt`, refcount, cached DIMM list) means multi-device behavior is intentionally collapsed into one logical MC.

## Test/Build Signals
- Module only initializes if GHES devices exist.
- DMI scan success and notifier registration are the primary runtime signals.
- No direct tests exist; validation is through injected/real firmware CPER events and correct DIMM label mapping.
