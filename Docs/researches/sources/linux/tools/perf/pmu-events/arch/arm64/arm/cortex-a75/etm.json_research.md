# Research: sources/linux/tools/perf/pmu-events/arch/arm64/arm/cortex-a75/etm.json

## Purpose
Defines Embedded Trace Macrocell external output events exposed through the core PMU event table. This file is scoped to `cortex-a75` and contributes the `etm` table under the Arm64 Arm CPU PMU event hierarchy.

## Important APIs/Data Structures
- JSON shape: top-level array with 2 entries; schema keys seen here are `PublicDescription`, `EventCode`, `EventName`, `BriefDescription`.
- Event inventory: 2 implementation-defined named events in `EventName`; 2 explicit event selector codes in `EventCode`.
- Named implementation events include `ETM_EXT_OUT0`, `ETM_EXT_OUT1`.
- Descriptive metadata: 2 entries carry `PublicDescription`; 2 entries carry `BriefDescription`.

## Control Flow
The JSON is data only. Perf imports the event rows during PMU event-table generation, then runtime perf selection maps the names to event selectors for matching Cortex-A75 systems.
Entry order mainly affects generated table order and display order; event identity comes from `ArchStdEvent` or `EventName` plus any `EventCode`.

## Dependencies
- Depends on Arm ETM event encodings and perf pmu-events generation for the Cortex-A75 event map.
- Rows that use `ArchStdEvent` depend on the shared architectural event database for the final event code and description; rows with `EventCode` define model-specific selectors locally.

## Integration Points
- Integrated through `tools/perf/pmu-events` as part of the generated perf PMU event tables for Arm64 CPU model `cortex-a75`.
- Consumed by perf list/stat/record front ends after CPU identification maps the running system to this model-specific event directory.
- Trace-facing events integrate with CoreSight/trace-related PMU exposure rather than ordinary cache or instruction-retirement profiling alone.

## Risks
- ETM external output events depend on trace hardware wiring; valid JSON does not guarantee the external signal is routed or enabled on every platform.
- CPU model matching is critical; using this table on a different Cortex/Neoverse generation can expose events that are absent, differently encoded, or differently interpreted.

## Test/Build Signals
- `python3 -m json.tool <file>` should parse the file without errors; malformed JSON blocks perf PMU table generation.
- Building `tools/perf` should regenerate pmu-events tables without schema warnings for this file.
- `perf list` on matching hardware should show the relevant event aliases/names, and `perf stat -e <event>` should either count or report a clear unsupported-event error from the kernel PMU layer.
- Cross-checking against Arm PMU documentation for this core is the substantive validation for event meaning, because JSON syntax alone cannot prove the hardware signal is correct.
