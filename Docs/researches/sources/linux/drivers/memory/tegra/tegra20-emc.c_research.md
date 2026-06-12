# Research: sources/linux/drivers/memory/tegra/tegra20-emc.c

## Purpose

This file implements the Tegra20 external memory controller driver. It initializes EMC hardware, loads memory timing tables from device tree, coordinates clock-rate changes with timing-register updates, exposes debugfs rate limits, registers an ICC provider, initializes devfreq, handles refresh-overflow interrupts, and reads LPDDR2 mode registers to identify attached memory.

## Important APIs/data structures

- `emc_timing_registers` lists EMC timing register offsets populated from device-tree timing tables.
- `struct emc_timing` stores one supported EMC rate and register-value array.
- `enum emc_rate_request_type` and `struct emc_rate_request` track min/max rate constraints from devfreq, debugfs, and ICC.
- `struct tegra_emc` is the driver state: device, MC handle, ICC provider, clock notifier, EMC clock, mapped registers, timing table, debugfs state, rate constraints, devfreq data, LPDDR2 identity, and MRR error state.
- Clock notifier callbacks call `emc_prepare_timing_change()` before rate changes and `emc_complete_timing_change()` after or on abort.
- `tegra20_emc_load_timings_from_dt()` parses timing children with compatible `"nvidia,tegra20-emc-table"` and sorts them by rate.
- `emc_icc_set()` converts ICC bandwidth to an EMC minimum clock rate using the DRAM bus width.

## Control flow

Probe maps registers, validates bootloader EMC auto-suspend configuration, enables EMC/CAR clock-change handshaking, configures interrupts and debug bits, detects bus width and DRAM type, and reads LPDDR2 identity when applicable. It then finds the appropriate timing-table node by RAM code and optional LPDDR2 identity, loads timings, requests the IRQ, registers the clock round-rate callback and clock notifier, initializes OPP voltage/frequency data, sets driver data, initializes rate-request state, debugfs, ICC, and devfreq. During a clock change, the notifier writes timing shadow registers for the target rate before the clock changes and waits for the EMC/CAR handshake after the change.

## Dependencies

The driver uses Linux clock, Tegra clock callbacks, debugfs, devfreq, IRQ, MMIO, OF, OPP, sort, and interconnect APIs. It depends on Tegra fuse RAM-code reads, Tegra core OPP initialization, JEDEC LPDDR2 helpers, OF memory helpers, and local MC declarations. It assumes DT provides an EMC node, optional timing tables, an IRQ, and OPP data for voltage-safe rate changes.

## Integration points

The clock framework calls the driver's round-rate and notifier hooks. The OPP layer manages voltage before the EMC rate is changed. The interconnect provider exposes EMC-to-DRAM bandwidth constraints, while the MC driver supplies aggregate behavior through `soc->icc_ops`. Devfreq uses EMC hardware counters to estimate busy/total time under the simple_ondemand governor. Debugfs exposes `available_rates`, `min_rate`, and `max_rate` under `emc`. LPDDR2 timing-table matching integrates board DT data with runtime memory identification.

## Risks

Clock changes rely on valid timing tables and the bootloader setting either DRAM power-down or self-refresh on clock change; missing configuration fails probe. DT timing rates are converted from bus kHz to EMC Hz by multiplying by two, so unit mistakes can make all rate validation fail. `emc_request_rate()` applies the aggregate minimum through `dev_pm_opp_set_rate()`, so incompatible min/max requests return `-ERANGE`. The driver intentionally prevents module unload with `try_module_get(THIS_MODULE)`. Hardware MRR timeouts set `mrr_error`, causing timing-table selection by RAM identity to be skipped.

## Test/build signals

Build should cover `CONFIG_TEGRA20_EMC`, devfreq, OPP, interconnect, and Tegra clock callback support. Runtime checks include successful probe, SDRAM info logging, valid debugfs rate list, IRQ handling for refresh overflow, devfreq creation, ICC bandwidth requests changing minimum rate, and stable clock transitions across all timing-table entries. Useful failure signals are "bootloader didn't specify DRAM auto-suspend mode", "no memory timings", "emc-car handshake timeout", and "mode register read failed".
