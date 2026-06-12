# Research: sources/linux/drivers/edac/e752x_edac.c

## Purpose
This file implements EDAC support for Intel E7520/E7525/E7320 and i3100 memory controllers. It probes PCI configuration space, constructs DIMM/csrow topology, decodes a wide range of first/next global and DRAM-specific error registers, optionally exposes scrub rate control, and registers a companion generic PCI EDAC control.

## Important APIs/data structures
- `struct e752x_pvt`: per-controller state holding function 0/1 PCI devices, memory remap parameters, DIMM mapping state, and chip-specific descriptor info.
- `struct e752x_error_info`: snapshot of global, hub, NSI, system bus, memory buffer, and DRAM first/next error registers plus address/syndrome captures.
- `e752x_get_error_info()`: central register snapshot routine that reads first and next error banks and clears sticky status in hardware.
- `e752x_process_error_info()`: orchestrates decoding by global category and dispatches to hub/NSI/sysbus/membuf/DRAM handlers.
- `process_ce()`, `process_ue()`, `process_threshold_ce()`, and `process_ded_retry()`: DRAM-focused reporters that turn address/syndrome data into EDAC events.
- `e752x_init_csrows()` and `e752x_init_mem_map_table()`: topology builders from DRB/DRA/DRM/DDRCSR and related PCI config state.
- `set_sdram_scrub_rate()` / `get_sdram_scrub_rate()`: chipset-specific scrub bandwidth programming hooks exposed to EDAC sysfs.

## Control flow
- Module init runs `opstate_init()` to align global EDAC mode with module parameters, then registers a PCI driver.
- `e752x_init_one()` enables the device and calls `e752x_probe1()`.
- Probe locates the controller and error-reporting PCI functions, allocates an `mci`, sets capability and scrub hooks, builds row/DIMM mapping from PCI config registers, clears any pending initial error state, and adds the MC to the EDAC core.
- Probe also allocates a generic `edac_pci_ctl_info` so non-memory PCI parity/error reporting can coexist with the MC registration.
- Periodic or NMI-driven checking enters `e752x_check()`, which snapshots hardware via `e752x_get_error_info()` and then decodes everything through `e752x_process_error_info()`.
- Remove releases the generic PCI EDAC control, removes the MC from EDAC, drops PCI references, and frees the controller object.

## Dependencies
- PCI configuration-space access and Intel device IDs.
- EDAC MC and EDAC PCI support.
- Global EDAC opstate/module-parameter plumbing from the shared EDAC core.
- Chipset-specific scrub rate tables and legacy row/channel mapping logic within this file.

## Integration points
- The driver bridges both the memory-controller EDAC path and the generic EDAC PCI path, so it is one of the broader integrations in this directory.
- Global `edac_op_state`, `force_function_unhide`, `sysbus_parity`, and `report_non_memory_errors` module parameters change probe and decode behavior materially.
- `ctl_page_to_phys()` ties generic EDAC software scrub and logging back to chipset-specific memory remap windows.

## Risks
- Error decoding spans many first/next and fatal/nonfatal register classes; incorrect bit interpretation can lead to duplicate or misclassified reports.
- The code assumes legacy chipset topology rules and contains comments questioning mapping accuracy for some i3100 cases.
- Function-unhide and parity-enable behaviors depend on firmware/BIOS cooperation and can fail in platform-specific ways.
- This is older PCI EDAC code with substantial implicit chipset knowledge; maintenance risk is higher than in smaller platform drivers.

## Test/build signals
- Built as a PCI driver module with `MODULE_DEVICE_TABLE(pci, ...)`.
- Exposes module parameters for opstate and policy choices, which are strong integration signals for how the driver is expected to be exercised.
- Scrub control functions are wired into generic EDAC sysfs, so successful build/runtime integration shows up as `sdram_scrub_rate` visibility on the MC device.
- No dedicated selftests are embedded; validation is by probe success, PCI companion control creation, and correct error decode under injected or observed chipset faults.
