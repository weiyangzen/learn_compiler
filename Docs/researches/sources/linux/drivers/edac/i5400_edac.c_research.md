# Research: sources/linux/drivers/edac/i5400_edac.c

## Purpose
This driver provides EDAC support for Intel 5400 Seaburg FB-DIMM memory controllers. It discovers the controller's branch/channel/DIMM topology from multiple PCI companion functions, computes DIMM sizes from technology registers and AMB presence bits, enables FBD error reporting, decodes fatal, recoverable, correctable, and miscellaneous memory events, and can attach the generic EDAC PCI parity controller.

## Important APIs/Data Structures
- `struct i5400_pvt`: private state for companion PCI devices, MIR/TOLM state, per-branch MTR and AMB presence, and DIMM size matrix.
- `struct i5400_error_info`: hardware error snapshot for fatal and nonfatal FBD logs.
- Error decode helpers: `nrec_*`, `rec_*`, `extract_fbdchan_indx()`, and mask translation helpers `to_nf_mask()` / `from_nf_ferr()`.
- Discovery/topology helpers: `i5400_get_devices()`, `i5400_get_mc_regs()`, `calculate_dimm_size()`, `i5400_init_dimms()`.
- Runtime handlers: `i5400_get_error_info()`, `i5400_proccess_non_recoverable_info()`, `i5400_process_nonfatal_error_info()`, `i5400_check_error()`.

## Control Flow
Probe accepts device 16 function 0, allocates a branch/channel/slot EDAC topology, resolves all required companion PCI devices, reads MTR and AMB-present registers for both branches, computes DIMM sizes into an auxiliary matrix, fills EDAC DIMM descriptors as FB-DIMM with `S8ECD8ED` or `S4ECD4ED`, enables all relevant error bits, registers the memory controller with EDAC, clears stale errors, and optionally creates a generic PCI parity controller. Runtime polling snapshots fatal and nonfatal FBD registers, reads supporting NREC/REC logs when needed, clears hardware bits by writing them back, and reports fatal, uncorrectable, recoverable, corrected, or miscellaneous events based on translated error masks and recovered bank/rank/buffer/CAS/RAS information.

## Dependencies
- PCI multi-function discovery across several Intel 5400 devices.
- EDAC MC core and optional EDAC PCI parity support.
- `linux/string_choices.h` for readable debug output around throttle state.

## Integration Points
- Uses the newer branch/channel/slot EDAC layering rather than legacy csrows.
- Optionally adds generic PCI parity monitoring to complement memory-event handling.
- Shares EDAC global opstate policy via `opstate_init()`.

## Risks
- Nonfatal error bits need translation because hardware encoding differs between enable and status registers; mistakes there would misclassify events.
- Topology handling again depends on an auxiliary DIMM matrix because hardware-to-EDAC mapping is irregular.
- Companion PCI device discovery is mandatory; firmware enumeration issues prevent the driver from loading.

## Test/Build Signals
- `edac_op_state` module parameter controls poll/NMI behavior.
- Successful runtime signs include DIMM registration, enabled error masks, and optional PCI parity controller creation.
- No self-tests exist; practical validation requires real or injected controller error events.
