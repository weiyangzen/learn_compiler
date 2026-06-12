# Research: sources/linux/drivers/memory/tegra/tegra124-emc.c

## Purpose
This file implements the Tegra124/Tegra132 External Memory Controller driver. It loads board-specific EMC timing tables, coordinates safe SDRAM clock/timing changes through Tegra EMC clock callbacks, integrates OPP-managed voltage/rate changes, exposes debugfs rate bounds, and registers an interconnect provider for external-memory bandwidth requests.

## Important APIs and Data Structures
`struct tegra_emc` stores device state: EMC MMIO base, associated Tegra MC handle, EMC clock, DRAM type/bus width/device count, current and available timings, debugfs state, ICC provider, min/max rate requests, and a mutex protecting rate changes.

`struct emc_timing` stores one timing point: rate, burst register data, auto-calibration values, pad controls, mode-register values, Z-calibration parameters, config bits, and other sequencing fields. `struct emc_rate_request` stores min/max rate constraints for debugfs and ICC request sources.

Important functions include `tegra124_emc_prepare_timing_change()`, `tegra124_emc_complete_timing_change()`, `tegra124_emc_load_timings_from_dt()`, `emc_request_rate()`, debugfs get/set handlers, `emc_icc_set()`, `tegra124_emc_interconnect_init()`, `tegra124_emc_opp_table_init()`, and `tegra124_emc_probe()`.

## Control Flow
Probe maps EMC registers, obtains the common Tegra MC through `devm_tegra_memory_controller_get()`, reads the fuse RAM code, finds the matching timing-table child node, loads and sorts timing entries, reads current hardware state through `emc_init()`, installs EMC clock change callbacks, obtains the `emc` clock, initializes the OPP table with supported hardware from speedo ID, initializes rate request bounds, optionally creates debugfs files, registers ICC nodes, and prevents module unload.

Timing changes are split between prepare and complete callbacks called by the Tegra EMC clock implementation. Prepare finds the target timing, determines DLL on/off changes, clears clock-change status, disables power features and deep-power-down selections as needed, updates pad/bias state, disables auto-calibration if required, writes burst shadow registers, asks the common MC driver to write matching EMEM arbitration configuration, queues CCFIFO writes, handles DDR3/LPDDR mode register sequencing, disables refresh/self-refresh as required, and waits for clock-change completion. Complete applies post-change calibration, refresh, ZQ calibration, and final saved timing state.

Rate requests combine multiple min/max sources. Debugfs and ICC each set their requested bounds; `emc_request_rate()` merges all bounds and calls `dev_pm_opp_set_rate()` so voltage follows the OPP table. ICC converts bandwidth to an EMC clock floor using DDR sampling and DRAM bus width.

## Dependencies
The driver depends on the Tegra MC core, Tegra fuse speedo/RAM-code APIs, Tegra EMC clock callbacks, PM OPP, common clock framework, interconnect provider APIs, debugfs, OF timing tables, sorting, and raw MMIO. It uses the common MC helper `tegra_mc_write_emem_configuration()` during timing changes.

## Integration Points
OF compatibles are `nvidia,tegra124-emc` and `nvidia,tegra132-emc`. The driver requires a `nvidia,memory-controller` phandle, RAM-code keyed timing child nodes, OPP data, and an `emc` clock. It integrates with the common MC driver for EMEM timing writes and device-count information, with the clock driver through `tegra124_clk_set_emc_callbacks()`, with debugfs under `/sys/kernel/debug/emc`, and with interconnect consumers through EMC/EMEM ICC nodes.

## Risks
The timing-change sequence is highly ordered and hardware-specific; missing or incorrect DT timing fields can break memory clock changes. If no RAM-code timing node is found, probe continues, but available dynamic timing changes are limited. Rate bounds from debugfs and ICC can conflict and return `-ERANGE`. The driver intentionally prevents module unload after probe. ICC bandwidth conversion depends on correct DRAM bus width detection.

## Test and Build Signals
Build requires `CONFIG_TEGRA124_EMC` plus Tegra MC and OPP support. Runtime signals include successful timing-table load for the fuse RAM code, OPP table initialization with speedo hardware mask, debugfs `available_rates` showing sorted rates, valid `min_rate`/`max_rate` updates, ICC bandwidth requests changing the EMC rate through OPP, and stable memory operation across clock changes. Missing timing DT data is reported with an informational message naming the RAM code.
