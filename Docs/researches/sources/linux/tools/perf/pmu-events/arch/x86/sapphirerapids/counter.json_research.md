# Research: sources/linux/tools/perf/pmu-events/arch/x86/sapphirerapids/counter.json

## Purpose
This JSON file records the available fixed and generic counter counts for Sapphire Rapids PMU units. Perf uses this hardware-capacity data to understand how many events can be scheduled for each unit and to describe the core and uncore counting resources for this CPU family.

## Important APIs/data structures
The file is a JSON array of 16 unit objects. Each object uses `Unit`, `CountersNumFixed`, and `CountersNumGeneric`. The `core` unit has 4 fixed counters and 8 generic counters. Uncore units listed here include `PCU`, `IRP`, `M2PCIe`, `IIO`, `iMC`, `M2M`, `M3UPI`, `UPI`, `CHA`, `CXLCM`, `CXLDP`, `MCHBM`, `M2HBM`, `UBOX`, and `MDF`, with generic counter counts ranging from 2 to 8 and no fixed counters.

## Control flow
There is no procedural control flow. Perf's pmu-events parser loads each row as declarative counter topology metadata. Later scheduling decisions and event descriptions can use the per-unit counter counts when resolving whether a requested event set fits the available PMU resources.

## Dependencies
The file depends on the perf pmu-events counter metadata schema and the Sapphire Rapids PMU unit naming convention used by the sibling event files. The unit names must match perf's PMU unit identifiers for core and uncore devices, otherwise capacity metadata will not line up with the events it is meant to describe.

## Integration points
This file integrates with every Sapphire Rapids event JSON file that specifies a unit implicitly or explicitly. It is especially important for uncore event categories in sibling files outside this work item, because each uncore block has distinct counter capacity. The `core` row also contextualizes the `Counter` constraints in `cache.json`, `frontend.json`, `floating-point.json`, `memory.json`, `other.json`, and `pipeline.json`.

## Risks
Incorrect counter counts can cause perf to overestimate or underestimate schedulable events. That may produce avoidable multiplexing, rejected event groups, or misleading expectation about how many measurements can run concurrently. A second risk is stale uncore unit coverage if Sapphire Rapids variants expose different PMU instances or counter counts.

## Test/build signals
The primary build signal is successful pmu-events JSON validation and generated table compilation. Runtime signals include `perf list` showing Sapphire Rapids PMU units without parser warnings and `perf stat` event groups behaving consistently with the listed core and uncore counter capacities. Cross-checks should verify that every `Unit` string is accepted by the generated perf PMU map.
