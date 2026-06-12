# Research: sources/linux/drivers/edac/cpc925_edac.c

## Purpose
This file provides EDAC support for the IBM CPC925 bridge and memory controller. It covers both DRAM ECC reporting through the EDAC memory-controller API and non-memory fault reporting for the CPU interface and HyperTransport link via the generic `edac_device` API.

## Important APIs/data structures
- `struct cpc925_mc_pdata`: memory-controller private state, chiefly the register base, controller name, and computed memory sizing context.
- `struct cpc925_dev_info`: per-auxiliary-device descriptor used to register CPU and HT link EDAC devices with init/exit/check callbacks.
- `cpc925_init_csrows()`: derives row boundaries, grain, type, and DIMM metadata from MBMR/MBBAR state.
- `cpc925_mc_get_pfn()`: reconstructs physical PFN and page offset from the controller’s row/bank/column capture register encoding.
- `cpc925_mc_check()`: reads ECC exception state, decodes syndrome and address registers, and reports CE/UE events through `edac_mc_handle_error()`.
- `cpc925_cpu_check()` and `cpc925_htlink_check()`: non-memory polling callbacks that dump register state and account faults through `edac_device_handle_ue()` or `edac_device_handle_ce()`.
- `cpc925_add_edac_devices()` / `cpc925_del_edac_devices()`: register and unregister auxiliary `edac_device` instances sharing the same MMIO window.

## Control flow
- Module init prints a banner, forces `edac_op_state = EDAC_OPSTATE_POLL`, and registers a platform driver.
- `cpc925_probe()` reserves/map resources, derives channel count, allocates an `mci` with chip-select and channel layers, initializes capabilities and scrub hooks, and calls `cpc925_init_csrows()`.
- Probe then enables ECC reporting in controller registers with `cpc925_mc_init()`, registers the `mci` with EDAC, and separately adds CPU-interface and HT-link EDAC devices.
- Polling on the MC path reads `APIEXCP`; when ECC bits are present, the driver reads syndrome and address capture, reconstructs PFN/offset, distinguishes CE from UE, and reports through the EDAC core.
- Polling on auxiliary devices reads CPU or HT fault registers, logs detailed dumps, clears sticky bits where required, and increments generic EDAC device counters.
- Remove order matters: auxiliary devices are deleted before the MC because they share the controller MMIO mapping, then the driver removes the `mci`.

## Dependencies
- EDAC MC core and EDAC device core.
- Open Firmware / platform-device plumbing for device discovery and CPU node enumeration.
- Raw MMIO register access to the CPC925 bridge block.
- Optional software scrub reporting through `get_sdram_scrub_rate()`.

## Integration points
- DRAM errors use the full EDAC MC path, including PFN/offset and channel attribution.
- CPU-interface and HT-link faults live under the EDAC device hierarchy rather than the MC hierarchy.
- Shared MMIO across MC and auxiliary devices explains the remove sequencing and why the driver centrally creates/deletes the extra EDAC devices.

## Risks
- Address reconstruction in `cpc925_mc_get_pfn()` is hard-coded to the controller’s multiplexing layout; any mode mismatch produces misleading location data.
- The exit paths intentionally leave some detection bits enabled because toggling them later can trigger machine checks; this is pragmatic but surprising lifecycle behavior.
- CPU presence masking relies on Open Firmware CPU `reg` properties and assumptions about PI identifiers.
- Everything is poll-based, so transient hardware state that clears faster than the poll cadence may be missed.

## Test/build signals
- Built as a normal platform driver module with explicit `module_init()`/`module_exit()`.
- Runtime signals include successful MC registration plus creation of auxiliary EDAC devices named `"cpu"` and `"htlink"`.
- The file includes rich register dumps on detected faults, which is a primary debugging aid in lieu of dedicated selftests.
