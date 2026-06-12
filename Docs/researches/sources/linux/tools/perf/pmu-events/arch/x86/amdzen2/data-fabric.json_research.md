# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen2/data-fabric.json

## Purpose
Defines 12 AMD Zen 2 DFPMC data-fabric events for remote outbound data controllers and DRAM channel data controllers 0 through 7.

## Important APIs/data structures
The top-level structure is a JSON array with 12 entries. 12 entries define raw PMU aliases with `EventName`; representative names include `remote_outbound_data_controller_0`, `remote_outbound_data_controller_1`, `remote_outbound_data_controller_2`, `remote_outbound_data_controller_3`, `dram_channel_data_controller_0`, `dram_channel_data_controller_1`, `dram_channel_data_controller_2`, `dram_channel_data_controller_3`. The file uses explicit PMU `Unit` values: `DFPMC`. Observed fields are `EventCode`, `EventName`, `PerPkg`, `PublicDescription`, `UMask`, `Unit`.

## Control flow
Perf loads the aliases with Unit=DFPMC and programs the data-fabric PMU for package/fabric-level data movement monitoring.

## Dependencies
Depends on Zen 2 DFPMC topology and channel/controller numbering. The structure mirrors Zen 1 data-fabric events, supporting similar recommended data_fabric views.

## Integration points
Complements core cache and memory events by observing traffic through the Zen 2 data fabric and DRAM channels.

## Risks
Fabric counters are topology-scoped and can be affected by NUMA placement, channel configuration, and aggregation choices. They should not be interpreted as per-core events.

## Test/build signals
Build validation should preserve Unit=DFPMC. Runtime tests should confirm perf list visibility and counter changes under DRAM or remote-memory traffic.
