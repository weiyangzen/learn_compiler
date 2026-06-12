# Research: sources/linux/drivers/memory/tegra/tegra30-emc.c

## Purpose
This file implements the Tegra30 External Memory Controller driver. It programs EMC timing tables, coordinates EMC clock changes with the MC and clock framework, exposes debugfs rate controls, registers an interconnect provider, handles EMC interrupts, and manages suspend/resume state.

## Important APIs and Data Structures
- EMC register and bit definitions cover timing, refresh, mode-register, DLL, ZCAL, pad, self-refresh, clock-change, and interrupt registers.
- `emc_timing_registers[]` defines the DT timing array order.
- `struct emc_timing` stores one rate-specific timing table plus mode, calibration, dynamic self-refresh, ZCAL, and periodic QRST fields.
- `struct emc_rate_request` tracks min/max rate constraints for debugfs and ICC users.
- `struct tegra_emc` stores device state: MC reference, MMIO base, IRQ, clock notifier, timing array, mode state, bad-state flag, interconnect provider, debugfs files, and rate locks.
- `emc_clk_change_notify()` handles PRE/ABORT/POST clock-change notifications.
- `tegra30_emc_probe()` wires resources, hardware setup, timing-table loading, IRQ, clock notifier, OPP table, debugfs, and ICC provider.

## Control Flow
Probe maps registers, obtains the Tegra MC, initializes hardware, finds a memory-timing DT node matching the RAM code, loads and sorts timings, requests IRQ, registers clock notifier callbacks, initializes OPP/rate state, creates debugfs, and registers ICC nodes. During a clock rate change, PRE disables the EMC IRQ and calls `emc_prepare_timing_change()`, which finds the target timing, disables dynamic self-refresh, updates MC arbiter configuration, presets VREF/DQS state, writes shadow timing registers, updates MC EMEM configuration, prepares mode-register/self-refresh operations, and places EMC flow-control markers. POST waits for clock-change completion, restores refresh/autocal/self-refresh settings, updates timing, and clears `bad_state`. ABORT marks that the configuration cannot be reverted cleanly.

## Dependencies
- Uses Linux platform, IRQ, clock notifier, debugfs, OPP, interconnect, OF, and poll-timeout APIs.
- Depends on Tegra MC helpers for EMEM configuration, device count, and MC register access.
- Reads LPDDR information through JEDEC DDR helpers and Tegra RAM code.
- Integrates with Tegra clock callbacks through `tegra20_clk_set_emc_round_callback()` and related EMC/MC clock preparation helpers.

## Integration Points
- Device-tree timing children provide `clock-frequency`, `nvidia,emc-configuration`, and mode/calibration properties.
- The Tegra MC driver must provide matching MC timing rates; `emc_check_mc_timings()` enforces count and rate equality.
- Debugfs exposes `/sys/kernel/debug/emc/available_rates`, `min_rate`, and `max_rate`.
- ICC integration creates EMC and EMEM nodes and converts memory bandwidth votes into EMC minimum rates.
- Suspend/resume uses exclusive clock-rate ownership and reinitializes hardware on resume.

## Risks
- Clock-change sequencing touches DRAM timing and self-refresh paths; failures can leave `bad_state` set and risk system hangs.
- DT timing array ordering must match `emc_timing_registers[]`.
- Missing or mismatched MC timings prevent timing-table use.
- LPDDR mode-register read failures cause timing lookup by RAM code to be skipped.
- `try_module_get(THIS_MODULE)` intentionally prevents unloading, so cleanup paths are limited.

## Test and Build Signals
- Build signal is successful compilation with Tegra30 MC, OPP, clock, and ICC support.
- Probe logs should report attached DRAM type/device count and timing table range for the RAM code.
- Runtime tests should exercise OPP/clock rate transitions, debugfs min/max changes, ICC bandwidth votes, suspend/resume, and refresh-overflow IRQ logging.
