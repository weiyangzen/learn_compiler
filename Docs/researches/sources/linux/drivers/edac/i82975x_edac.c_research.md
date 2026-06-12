# Research: sources/linux/drivers/edac/i82975x_edac.c

## Purpose
`i82975x_edac.c` supports Intel 82975X DDR2 memory hubs. It maps the controller MCHBAR window, discovers channel/rank layout from MMIO row-boundary registers, decodes ECC error addresses that include channel and extended address bits, and reports CE/UE events through the EDAC core.

## Important APIs/data structures
- `struct i82975x_pvt`: stores the mapped `mch_window`.
- `struct i82975x_error_info`: error status snapshot including `EAP`, `XEAP`, syndrome, and inferred channel bit.
- `dual_channel_active()`: checks whether both channel DRB tables match, which is used as the symmetric-dual-channel heuristic.
- `i82975x_init_csrows()`: populates per-csrow DIMM entries from channel-specific DRB registers.
- `i82975x_get_error_info()` / `i82975x_process_error_info()`: capture, acknowledge, and decode ECC events.
- `i82975x_probe1()`: maps `MCHBAR`, validates ECC enablement, allocates the EDAC controller, and registers it.

## Control flow
Module init uses the same legacy pattern as nearby Intel EDAC drivers: `opstate_init()`, PCI driver registration, then optional manual `pci_get_device()` probing if needed. `i82975x_init_one()` enables the PCI device and calls `i82975x_probe1()`.

Probe reads the `MCHBAR` register, verifies it is enabled, and maps a 4 KiB MMIO window. It reads both channel DRC registers and refuses to continue if ECC is disabled on both channels. The driver then infers whether the system is in a symmetric dual-channel mode with `dual_channel_active()`, allocates an EDAC controller, and fills DIMM entries using `i82975x_init_csrows()`.

`i82975x_init_csrows()` reads DRB values from channel 0 or channel 1 MMIO blocks depending on the index, expands each boundary from 32 MiB granularity into page counts, doubles the cumulative size when interleaved dual-channel is active, and assigns `MEM_DDR2`, `DEV_X8`, grain `128 bytes`, and `EDAC_SECDED`.

Polling uses `i82975x_check()`. The error path captures `ERRSTS`, `EAP`, `XEAP`, `DES`, and syndrome, then handles the CE-overwritten-by-UE race. Address decoding removes the low channel-select bit from `EAP`, optionally adds bit 32 from `XEAP`, converts to a page, resolves the csrow, and computes an intra-page offset from the DIMM grain. The resulting CE or UE is emitted through EDAC with row/channel location information.

## Dependencies
- Linux PCI config space plus MMIO mapping of MCHBAR.
- EDAC core memory-controller registration and event reporting APIs.
- `edac_module.h` shared helpers.

## Integration points
- PCI driver for Intel 82975 host bridge IDs.
- One EDAC `mem_ctl_info` per controller, with chip-select and channel layers.
- Optional generic PCI EDAC helper is not created here; this file focuses on the memory controller itself.
- Scrub mode is marked as `SCRUB_HW_SRC`, exposing hardware scrub capability to the EDAC core.

## Risks
- Dual-channel detection is heuristic: it assumes symmetric/interleaved configurations when the DRB tables match and treats all others as effectively single-channel.
- The file has a suspicious `i82975x_registered` flag that is initialized but not obviously toggled, so the remove/exit fallback path looks fragile.
- As with other legacy Intel drivers, the non-atomic error snapshot can lose CE detail when a UE arrives concurrently.
- If page decoding fails, the driver logs raw `XEAP`/`EAP` data and drops the event, so bad DIMM-boundary state can hide real errors.

## Test/build signals
- Build signals: depends on PCI, IO mapping, and EDAC.
- Probe-time signals: debug output includes MCHBAR, ECC enablement, DRB tables, and optional timing prints under `i82975x_DEBUG_IOMEM`.
- Runtime signals: EDAC emits CE/UE reports with page and offset, plus an explicit overwrite warning event.
- Good regressions include single- versus dual-channel row decoding, extended-address handling with `XEAP`, and cleanup of mapped MCHBAR windows.
