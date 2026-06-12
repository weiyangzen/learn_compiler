# Research: sources/linux/drivers/edac/i82875p_edac.c

## Purpose
`i82875p_edac.c` provides EDAC support for Intel 82875P/E7210 memory hubs. It exposes the controller's DDR DIMM topology, works around a hidden overflow device used for DRAM row boundary MMIO, polls ECC status registers, and reports CE/UE memory events to the EDAC core.

## Important APIs/data structures
- `struct i82875p_pvt`: stores the overflow PCI device and its MMIO window.
- `struct i82875p_error_info`: captured status, address, destination, syndrome, and re-read status values.
- `i82875p_setup_overfl_dev()`: finds or exposes hidden device 6, requests its BAR, and maps its MMIO window.
- `i82875p_init_csrows()`: reads DRB values from the overflow MMIO window and populates per-channel DIMM capacities.
- `i82875p_get_error_info()` / `i82875p_process_error_info()`: capture, acknowledge, and interpret ECC error records.
- `dual_channel_active()`: computes the active channel count from `DRC`.

## Control flow
Initialization follows the older EDAC pattern: `opstate_init()`, PCI driver registration, and a manual `pci_get_device()` fallback if the normal probe path misses the controller. `i82875p_init_one()` enables the device and delegates to `i82875p_probe1()`.

`i82875p_probe1()` first calls `i82875p_setup_overfl_dev()`. That routine may deliberately unhide device 6 by setting a config bit, then scans the single device, enables it, optionally requests regions, and maps BAR0. Probe reads the `DRC` controller mode from the overflow window to determine single- versus dual-channel operation and sizes the EDAC topology accordingly.

`i82875p_init_csrows()` walks DRB registers, computes cumulative row boundaries, divides capacity across active channels, and assigns `MEM_DDR`, `EDAC_SECDED` or `EDAC_NONE`, and a 4 KiB grain. Probe clears any stale error status, registers the controller with EDAC, and creates an optional generic PCI EDAC helper object.

Polling uses `i82875p_check()`. Error capture double-reads `ERRSTS` around `EAP`, `DES`, and `DERRSYN` because a CE may be overwritten by a UE. `i82875p_process_error_info()` reports the overwrite case explicitly, converts the error address to a page, resolves the row, and reports either UE or CE. For corrected errors it uses `DES` to select the channel in multi-channel mode.

## Dependencies
- Linux PCI plus MMIO mapping for the hidden overflow device.
- EDAC core APIs for chip-select/channel topology and event reporting.
- `edac_module.h` common EDAC helpers.

## Integration points
- PCI registration for the 82875 host bridge plus internal handling of hidden device 6.
- Generic PCI EDAC control registration via `edac_pci_create_generic_ctl()`.
- EDAC core integration through `edac_mc_add_mc()` and `edac_mc_handle_error()`.

## Risks
- Correct behavior depends on unhiding and mapping a BIOS-hidden overflow device; platform firmware quirks can break initialization.
- Resource ownership of the overflow device is unusual and partly conditional on `CORRECT_BIOS`; cleanup paths are easy to get wrong.
- The driver assumes a single controller instance and manual fallback probe semantics similar to other legacy EDAC drivers.
- Error information is subject to CE/UE races and therefore may still lose detail even with the double-read pattern.

## Test/build signals
- Build signals: requires PCI, IO mapping, and EDAC support.
- Probe-time signals: logs dual-channel versus single-channel mode and row-boundary decoding under debug.
- Runtime signals: corrected and uncorrected events, plus explicit "UE overwrote CE" reports.
- Regression targets should include hidden-device discovery, BAR mapping failure paths, row-capacity division across channels, and error acknowledgment behavior.
