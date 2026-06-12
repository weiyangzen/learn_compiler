# Research: sources/linux/drivers/edac/i7300_edac.c

## Purpose
`i7300_edac.c` is the EDAC memory-controller driver for Intel 7300/Clarksboro chipsets with FB-DIMM DDR2 memory. It discovers the controller's branch/channel/slot topology, decodes DIMM geometry from MTR registers, enables chipset error reporting, and converts chipset global/FBD error registers into EDAC memory events.

## Important APIs/data structures
- `struct i7300_pvt`: driver-private state holding PCI function references, cached controller registers, decoded DIMM info, and a scratch print buffer.
- `struct i7300_dimm_info`: per-slot/per-channel decoded DIMM capacity in megabytes.
- `struct mem_ctl_info`: EDAC core object populated with a 3-layer topology: branch, channel, slot.
- Key routines:
- `i7300_get_devices()`: acquires the device 16.* and branch 21/22 PCI functions needed for enumeration and error handling.
- `i7300_get_mc_regs()`: reads controller-wide settings such as TOLM, mirror/single-channel mode, MIR, and invokes DIMM discovery.
- `decode_mtr()`: interprets a branch MTR entry into capacity, device width, memory type, and EDAC mode.
- `i7300_process_error_global()` and `i7300_process_fbd_error()`: decode global fatal/non-fatal conditions and FB-DIMM ECC/address errors.
- `i7300_enable_error_reporting()` / `i7300_clear_error()`: unmask and acknowledge chipset error sources.

## Control flow
Module startup calls `opstate_init()` and registers a PCI driver keyed on the i7300 error-function device ID. `i7300_init_one()` only accepts function 0, allocates the `mem_ctl_info`, allocates private scratch storage, then gathers the companion PCI functions with `i7300_get_devices()`.

After device acquisition, `i7300_get_mc_regs()` reads AMB base, TOLM, controller mode bits, and memory-interleave ranges. It then calls `i7300_init_csrows()`, which reads per-branch AMB present registers and MTR registers for all eight slots. `decode_mtr()` computes DIMM size from DRAM bank/row/column/rank fields and selects `EDAC_SECDED`, `EDAC_S8ECD8ED`, or `EDAC_S4ECD4ED` depending on single-channel versus lockstep mode and chip width.

If DIMM discovery succeeds, probe enables hardware error reporting, registers the controller with EDAC via `edac_mc_add_mc()`, clears stale error state, and optionally creates a generic PCI EDAC companion.

At runtime polling uses `i7300_check_error()`, which first looks for miscellaneous global fatal/non-fatal conditions and then reads the FBD fatal and non-fatal registers. Fatal entries decode bank/rank/RAS/CAS from `NRECMEMA/B` and emit `HW_EVENT_ERR_FATAL`. Non-fatal FBD errors read syndrome and channel-selection state from `REDMEMA/REDMEMB` and emit corrected events via `edac_mc_handle_error()`.

## Dependencies
- Linux PCI config-space helpers for all controller access.
- EDAC core APIs such as `edac_mc_alloc()`, `edac_get_dimm()`, `edac_mc_add_mc()`, and `edac_mc_handle_error()`.
- `edac_module.h` helpers such as `opstate_init()` and EDAC debug/printing macros.
- FB-DIMM register model documented by the Intel 7300 chipset datasheet.

## Integration points
- Registers as a PCI EDAC driver for Intel i7300 MCH error devices.
- Uses EDAC core topology layers `BRANCH`, `CHANNEL`, and `SLOT`, which is more detailed than older csrow-only drivers.
- Creates an optional generic PCI EDAC control object with `edac_pci_create_generic_ctl()` for non-memory PCI error visibility.
- Error reporting is integrated through `edac_mc_handle_error()`, allowing the generic EDAC infrastructure to expose memory events to userspace.

## Risks
- The driver relies on multiple companion PCI functions; broken BIOS enumeration of device 16.1/16.2 or branch 21/22 prevents operation.
- Channel and branch mapping for non-fatal FBD errors is subtle and partly inferred from bitfields like `REDMEMB` bit 17.
- DIMM sizing is derived from MTR formulas and assumes the documented FB-DIMM organization; mismatches would produce wrong capacity/label data.
- Global error handling reports only the first set bit found in each global register, so concurrent multiple conditions are compressed into a single emitted message.

## Test/build signals
- Build signals: compiles only with PCI and EDAC support; uses `linux/string_choices.h` and modern EDAC layer APIs.
- Probe-time signals: logs single-mode versus mirrored mode, ECC/retry enablement, MIR ranges, and decoded DIMM sizes under EDAC debug.
- Runtime signals: corrected, fatal, and miscellaneous errors surface through `edac_mc_handle_error()` and `edac_mc_chipset_printk()`.
- Regression focus should cover DIMM discovery on single-channel and mirrored configurations, plus acknowledgment/clearing of both global and FBD error registers.
