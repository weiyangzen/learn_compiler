# Research: sources/linux/drivers/edac/armada_xp_edac.c

## Purpose
This file implements two Marvell Armada XP-family EDAC frontends. The first registers the SDRAM controller as an EDAC memory controller and polls controller registers for ECC events. The second registers the Aurora L2 cache controller as a generic `edac_device` and reports cache ECC or parity faults through the non-memory EDAC path.

## Important APIs/data structures
- `struct axp_mc_drvdata`: SDRAM-side private state, storing the MMIO base, effective bus width, chip-select interleave flags, and a reusable message buffer.
- `struct aurora_l2_drvdata`: L2-side private state, including MMIO base, report buffer, and debugfs-backed injection knobs when `CONFIG_EDAC_DEBUG` is enabled.
- `axp_mc_calc_address()`: reconstructs a byte address from captured row/bank/column/chip-select fields, with different formulas for 64-bit, 32-bit, and reduced-width buses.
- `axp_mc_check()`: polling callback that reads SDRAM error state, clears counters/cause bits, emits aggregate “details unavailable” reports for older events, and emits a detailed final report via `edac_mc_handle_error()`.
- `axp_mc_read_config()`: populates DIMM metadata from controller configuration registers, including size, device width, memory type, and EDAC mode.
- `aurora_l2_check()`: reads cache error count and capture registers, decodes source/transaction/error class, and reports through `edac_device_handle_ce()` or `edac_device_handle_ue()`.
- Integration uses `edac_mc_alloc()/edac_mc_add_mc()` for SDRAM and `edac_device_alloc_ctl_info()/edac_device_add_device()` for L2.

## Control flow
- Module init rejects registration if GHES already owns EDAC devices, forces `edac_op_state = EDAC_OPSTATE_POLL`, and registers two platform drivers.
- `axp_mc_probe()` maps MMIO, validates that SDRAM ECC is enabled, allocates an `mci`, configures one chip-select layer with four slots, reads DIMM geometry, clears controller error state, and registers the controller with the EDAC core.
- Periodic polling enters `axp_mc_check()`, where the driver snapshots registers, clears hardware status, adjusts counts so the most recent captured event is not double-counted, then reports aggregate and detailed CE/UE events.
- `aurora_l2_probe()` maps MMIO, warns if parity/ECC bits are disabled in `L2X0_AUX_CTRL`, allocates a one-instance/one-block `edac_device`, clears capture registers, registers the device, and optionally exposes debugfs injection fields.
- `aurora_l2_poll()` runs `aurora_l2_check()` and then, in debug builds, applies any requested fault-injection register writes.
- Remove paths unregister from EDAC core and free the allocated control structures.

## Dependencies
- Linux EDAC core APIs from `edac_mc.h`, `edac_device.h`, and `edac_module.h`.
- OF/platform infrastructure: `of_match_device()`, `devm_platform_ioremap_resource()`, `platform_set_drvdata()`.
- ARM cache controller register definitions from `cache-l2x0.h` and `cache-aurora-l2.h`.
- Optional EDAC debugfs helpers for fault injection and inspection.

## Integration points
- SDRAM faults are surfaced through `edac_mc_handle_error()`, so they feed the standard MC counters, sysfs, tracepoints, and optional scrub logic.
- L2 faults go through `edac_device_handle_*()`, integrating with the EDAC device hierarchy rather than the memory-controller hierarchy.
- The SDRAM probe hard-codes a single MC index (`edac_mc_alloc(0, ...)`), so coexistence assumptions are simple and local.
- The driver relies on machine compatibility strings to halve the effective bus width on selected Armada variants.

## Risks
- `aurora_l2_check()` reports remaining correctable events with `edac_device_handle_ue()` instead of the CE path; if intentional it is unusual, and if accidental it misclassifies overflow CEs.
- The address reconstruction logic is tightly tied to the Armada address-multiplexing scheme; bad width or interleave interpretation yields misleading PFN/offset data.
- Polling clears capture registers before higher-level consumers can re-read them, so debugging depends on this driver’s decode being correct.
- Probe refuses operation when ECC is not enabled in firmware, so functionality depends on bootloader or firmware setup rather than driver fallback.

## Test/build signals
- Built as a normal kernel module with `module_init()`/`module_exit()` and two `platform_driver` registrations.
- DT binding signals are the OF match tables for `"marvell,armada-xp-sdram-controller"` and `"marvell,aurora-system-cache"`.
- The implementation is poll-only; runtime validation is driven by observing EDAC counters/logs rather than IRQ paths.
- `CONFIG_EDAC_DEBUG` materially changes behavior by enabling debugfs injection nodes for the L2 block.
