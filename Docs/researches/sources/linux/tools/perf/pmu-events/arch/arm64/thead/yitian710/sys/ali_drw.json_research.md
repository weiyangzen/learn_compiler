# Research: sources/linux/tools/perf/pmu-events/arch/arm64/thead/yitian710/sys/ali_drw.json

## Purpose
This file defines 53 system PMU events for the Thead/Alibaba Yitian710 `ali_drw` unit. The events focus on DDR/DRAM controller activity, host-interface reads and writes, DFI data cycles, command types, hazards, power-management states, refresh and mode operations, CHI traffic, and violation counters.

## Important APIs/data structures
Each entry uses `EventName`, `ConfigCode`, `BriefDescription`, `Unit`, and `Compat`. The unit and compatibility string are both `ali_drw`, which identifies the sys PMU device. Representative events include `hif_rd_or_wr`, `hif_wr`, `hif_rd`, `dfi_wr_data_cycles`, `dfi_rd_data_cycles`, `op_is_activate`, `op_is_rd`, `op_is_wr`, `write_combine`, `raw_hazard`, `selfref_mode_rk0`, `op_is_refresh`, `chi_txreq`, and `ddr_cycles`.

## Control flow
Perf generation imports this sys PMU table and emits aliases scoped to the `ali_drw` PMU. At runtime, perf resolves the alias against a matching sysfs PMU with the `ali_drw` compatibility and programs the `ConfigCode` into that uncore/sys PMU rather than a core CPU PMU.

## Dependencies
The file depends on the Yitian710 system PMU driver exposing an `ali_drw` PMU and on the perf JSON schema for uncore/sys PMUs using `Unit`, `Compat`, and `ConfigCode`. It also depends on event encodings matching the hardware DRAM controller documentation.

## Integration points
The raw events are direct inputs to `metrics.json` in the same directory, which computes DDR read and write bandwidth. They also integrate with perf list/stat workflows for memory-controller profiling on Yitian710 systems.

## Risks
Sys PMU events are hardware-block-specific, so aliases must be scoped correctly to avoid conflicts with core PMU events. Bandwidth or command-rate analysis can be wrong if `ddr_cycles`, DFI cycles, or CHI traffic events are misencoded or if the PMU driver exposes a different compatibility name.

## Test/build signals
Signals include valid JSON, generated aliases with the `ali_drw` unit, and successful `perf list` discovery on Yitian710 systems. Runtime tests should confirm that read/write and DFI counters change under memory bandwidth workloads and that `ddr_cycles` is available for metric expressions.
