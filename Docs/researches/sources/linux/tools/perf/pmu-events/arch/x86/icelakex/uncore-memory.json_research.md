# Research: sources/linux/tools/perf/pmu-events/arch/x86/icelakex/uncore-memory.json

## Purpose
This JSON file defines 186 Ice Lake Xeon uncore memory-controller PMU events for perf's `pmu-events` database. It describes iMC and `imc_free_running` counters for DRAM, PMM, read/write queues, scheduler-buffer activity, power states, refreshes, precharges, throttling, and memory-controller clock ticks.

## Important APIs/data structures
The file is a JSON array of event objects consumed as data by perf's PMU event tooling. Important fields are `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, `BriefDescription`, and `PublicDescription`; `Experimental` and `Deprecated` mark event maturity or replacement status. Most entries use `Unit: "iMC"` and counters `0,1,2,3`; `UNC_M_CLOCKTICKS_FREERUN` uses `Unit: "imc_free_running"` and counter `4`, while `UNC_M_HCLOCKTICKS` uses the fixed iMC counter.

## Control flow
There is no executable control flow in the file. At build time, perf's event-table generator parses the array, validates the schema, and emits searchable event metadata. At runtime, `perf list` and `perf stat -e <event>` resolve names such as `UNC_M_CAS_COUNT.RD`, `UNC_M_PMM_CMD1.ALL`, and `UNC_M_SB_OCCUPANCY.RDS` to PMU encodings for the matching Ice Lake Xeon model.

## Dependencies
The entries depend on perf's JSON schema conventions for x86 PMU events and on kernel PMU drivers exposing Ice Lake Xeon uncore units with matching `iMC` and `imc_free_running` unit names. The semantics are hardware-specific: event codes and masks must match the iMC event select registers, and `PerPkg: "1"` indicates package-scoped accounting rather than per-core accounting.

## Integration points
The file integrates with the architecture map for `arch/x86/icelakex`, the generated perf event tables, `perf list`, and user metrics that refer to memory-controller events. It complements other Ice Lake Xeon uncore files for cache, interconnect, IO, and power by covering the memory-controller side of package-level behavior.

## Risks
The largest risk is semantic drift from the hardware event tables: wrong `EventCode`, `UMask`, `Counter`, or `Unit` values would make perf program the wrong counter or fail to schedule an event. Many events are marked `Experimental`, so downstream tools should avoid treating their presence as a stable ABI. Queue occupancy and cycle events are easy to misinterpret because some count inserts, some count cycles non-empty or full, and others accumulate occupancy; derived analyses must preserve those distinctions.

## Test/build signals
Useful signals are successful JSON parsing, successful perf PMU event generation, and `perf list` showing the Ice Lake Xeon `UNC_M_*` events under the expected iMC units. Runtime smoke tests should use representative events such as `UNC_M_CAS_COUNT.RD`, `UNC_M_CAS_COUNT.WR`, `UNC_M_CLOCKTICKS`, and the free-running clock event on supported hardware; unsupported hardware should simply not expose these model-specific events.
