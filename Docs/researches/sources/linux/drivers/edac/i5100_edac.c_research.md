# Research: sources/linux/drivers/edac/i5100_edac.c

## Purpose
This driver handles Intel 5100 memory controllers. It models the controller's dual independent channels in the EDAC MC framework, reads SPD bytes to infer DIMM rank layout, decodes memory error logs for corrected and uncorrected events, maintains hardware scrub operation through delayed work, and exposes debugfs-based ECC injection controls.

## Important APIs/Data Structures
- `struct i5100_priv`: private state for SPD-derived rank maps, interleave state, MTR data, companion PCI devices, delayed scrub work, and injection controls.
- Mapping helpers: `i5100_rank_to_slot()`, `i5100_csrow_to_rank()`, `i5100_csrow_to_chan()`, `i5100_npages()`.
- Runtime error path: `i5100_read_log()` and `i5100_check_error()`.
- Scrub control: `i5100_refresh_scrubbing()`, `i5100_set_scrub_rate()`, `i5100_get_scrub_rate()`.
- Topology initialization: `i5100_init_dimm_layout()`, `i5100_init_interleaving()`, `i5100_init_mtr()`, `i5100_init_csrows()`.
- Injection/debugfs: `i5100_do_inject()`, `i5100_setup_debugfs()`.

## Control Flow
Probe binds only to device 16 function 1, enables the main controller, verifies ECC error detection is enabled, derives ranks-per-channel from the strapped mode bit, unmasks controller memory-error reporting, and enables companion channel-map and injection devices. It allocates a channel/slot EDAC topology, initializes delayed work for scrub refresh, preserves BIOS-initiated scrub activity if already enabled, reads SPD to infer DIMM rank counts, parses interleave and MTR data, fills EDAC DIMM descriptors, installs scrub-rate callbacks and polling error callback, registers the MC, and finally creates debugfs injection files. Runtime polling reads nonfatal memory error registers, resolves the channel, reads per-channel logs to decode syndrome/bank/rank/cas/ras, reports CE or UE, and clears the valid-log and status registers. The delayed work periodically restarts scrubbing when hardware signals that a full scrub pass completed.

## Dependencies
- PCI companion devices, EDAC MC core, delayed work, debugfs, and low-level SPD access through controller-specific command/data registers.
- Internal helpers from `edac_module.h`.

## Integration Points
- Exposes EDAC scrub-rate hooks to userspace.
- Uses EDAC debugfs support for injection rather than sysfs.
- Models DIMMs through EDAC while internally tracking controller chip-select mappings.

## Risks
- The DIMM chip-select mapping is partly heuristic and marked FIXME, so physical slot attribution may be imperfect.
- SPD access is controller-mediated and polled with busy bits; failures degrade topology accuracy.
- Error injection relies on experimentally derived device-19 behavior, noted in comments as undocumented.

## Test/Build Signals
- Debugfs nodes under `i5100_edac` are the main manual test surface.
- Scrub maintenance through delayed work is a strong runtime behavior signal.
- No unit tests are present; validation depends on controller logs, scrub control, and injection behavior.
