# Research: sources/linux/drivers/edac/i3200_edac.c

## Purpose
This driver implements EDAC support for Intel 3200/3210 memory hub controllers. It discovers the MCHBAR MMIO window, builds DIMM geometry from DRAM rank boundaries, polls ECC error logs from each channel, and reports CE/UE events through the EDAC MC core.

## Important APIs/Data Structures
- `struct i3200_priv`: stores the mapped MCHBAR window.
- `struct i3200_error_info`: captures status words and per-channel ECC error logs.
- Channel/topology helpers: `how_many_channels()`, `i3200_get_drbs()`, `i3200_is_stacked()`, `drb_to_nr_pages()`.
- Error path: `i3200_get_and_clear_error_info()`, `i3200_process_error_info()`, `i3200_check()`.
- Probe/remove lifecycle: `i3200_map_mchbar()`, `i3200_probe1()`, `i3200_remove_one()`.

## Control Flow
Probe maps the 64-bit MCHBAR, reads rank boundary tables for both channels, determines whether the controller is in single- or dual-channel mode and whether memory stacking is active, then allocates an EDAC MC object. It computes each DIMM's page count from DRB deltas, fills basic DIMM properties, clears any existing error bits, and registers the controller with EDAC. Runtime polling reads `ERRSTS` and the per-channel `ECCERRLOG` registers, handles the same CE-overwritten-by-UE race pattern as older Intel hubs, clears hardware status, and reports one event per channel depending on the `CE` or `UE` bits in the log.

## Dependencies
- PCI config access and MMIO mapping, including 64-bit non-atomic `readq`.
- EDAC MC core and internal helpers from `edac_module.h`.

## Integration Points
- Uses `opstate_init()` and the common EDAC MC polling model.
- Registers as a PCI driver for Intel 3200 host bridge IDs.

## Risks
- Error reports do not carry PFN or offset information, only row/syndrome/channel-derived placement.
- The MMIO mapping and stacked-memory interpretation are hardware-specific; bad register reads can distort the entire topology.
- Like i3000, the module has a fallback manual init path if normal driver binding does not happen.

## Test/Build Signals
- Controlled by `edac_op_state` module parameter.
- Successful build/runtime requires PCI and 64-bit MMIO log access support.
- No built-in injection or unit tests are present; practical validation is through hardware ECC events and MC registration.
