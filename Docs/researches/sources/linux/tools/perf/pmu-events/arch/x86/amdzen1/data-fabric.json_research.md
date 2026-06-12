# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen1/data-fabric.json

## Purpose
Defines 12 AMD Zen 1 data-fabric events for remote outbound data controllers and DRAM channel data controllers 0 through 7 using Unit=DFPMC.

## Important APIs/data structures
The top-level structure is a JSON array with 12 entries. 12 entries define raw PMU aliases with `EventName`; representative names include `remote_outbound_data_controller_0`, `remote_outbound_data_controller_1`, `remote_outbound_data_controller_2`, `remote_outbound_data_controller_3`, `dram_channel_data_controller_0`, `dram_channel_data_controller_1`, `dram_channel_data_controller_2`, `dram_channel_data_controller_3`. The file uses explicit PMU `Unit` values: `DFPMC`. Observed fields are `EventCode`, `EventName`, `PerPkg`, `PublicDescription`, `UMask`, `Unit`.

## Control flow
Perf loads the entries as DFPMC uncore/fabric aliases. Runtime collection programs the data-fabric PMU rather than ordinary core counters.

## Dependencies
Depends on Zen 1 DFPMC availability and controller/channel numbering. recommended.json data_fabric metrics refer to these aliases for remote and DRAM traffic observation.

## Integration points
Connects perf to Zen data-fabric traffic monitoring, complementing cache and memory core events with fabric-level data movement counters.

## Risks
Controller numbering is topology-specific. Package/fabric scope differs from thread or core scope, so affinity and aggregation choices affect interpretation.

## Test/build signals
Validate Unit=DFPMC in generated tables. Runtime signals are perf list visibility and counter movement under local/remote memory traffic when supported by hardware.
