# Research: sources/linux/drivers/edac/i5000_edac.c

## Purpose
This driver supports Intel 5000-class FB-DIMM memory controllers. It collects DIMM technology and population data from several companion PCI functions, builds a branch/channel/slot EDAC topology, enables controller error reporting, decodes fatal and non-fatal FBD memory events, and optionally installs generic PCI parity handling.

## Important APIs/Data Structures
- `struct i5000_pvt`: private state holding companion PCI devices, register snapshots, per-DIMM size matrix, and controller limits.
- `struct i5000_error_info`: captures fatal/nonfatal error registers and associated memory log fields.
- Discovery helpers: `i5000_get_devices()`, `i5000_get_mc_regs()`, `calculate_dimm_size()`, `i5000_init_csrows()`.
- Error handling: `i5000_get_error_info()`, `i5000_process_fatal_error_info()`, `i5000_process_nonfatal_error_info()`, `i5000_check_error()`.
- Enable/reporting helpers: `i5000_enable_error_reporting()`, plus module parameter `misc_messages`.

## Control Flow
Probe only accepts device 16 function 0, reads hardware limits for channels and DIMMs per channel, allocates a three-layer EDAC topology, and resolves companion functions for branch map/error and per-branch memory map devices. It then reads MTR/AMB-present data, computes per-slot/channel DIMM sizes, fills EDAC DIMM properties as FB-DIMM `S8ECD8ED`, enables error reporting if memory exists, registers the MC, clears stale errors, and optionally creates a generic PCI parity controller. Runtime polling reads fatal and non-fatal FBD registers, snapshots auxiliary memory logs when relevant, clears the hardware bits by writeback, and dispatches to fatal, uncorrectable, correctable, or miscellaneous error reporting paths based on error mask groups.

## Dependencies
- Multiple PCI companion functions for one memory controller complex.
- EDAC MC core plus EDAC PCI generic parity support from `edac_module.h`.
- FB-DIMM specific register semantics encoded locally.

## Integration Points
- Surfaces a branch/channel/slot EDAC hierarchy rather than legacy csrows.
- Optionally links PCI parity monitoring through `edac_pci_create_generic_ctl()`.
- Uses `opstate_init()` for global EDAC poll/NMI mode.

## Risks
- The driver depends on several companion PCI devices being discoverable; broken BIOS enumeration is treated as a hard failure.
- DIMM layout uses an internal auxiliary matrix because hardware topology does not map cleanly to EDAC layers, increasing maintenance complexity.
- Correctable versus uncorrectable decode logic is mask-heavy and sensitive to datasheet interpretation.

## Test/Build Signals
- `misc_messages` changes whether non-data events are surfaced as corrected EDAC reports.
- Runtime success is visible through EDAC registration, enabled error masks, and optional PCI parity controller creation.
- No self-tests are present; validation relies on hardware error injection or real controller events.
