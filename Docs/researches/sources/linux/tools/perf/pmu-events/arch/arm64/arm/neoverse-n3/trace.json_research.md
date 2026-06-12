# Research: sources/linux/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/trace.json

## Purpose
Defines trace buffer, trace external output, and cross-trigger PMU events. This file is scoped to `neoverse-n3` and contributes the `trace` table under the Arm64 Arm CPU PMU event hierarchy.

## Important APIs/Data Structures
- JSON shape: top-level array with 10 entries; schema keys seen here are `ArchStdEvent`, `PublicDescription`.
- Event inventory: 10 architectural-standard event references in `ArchStdEvent`.
- Architectural event aliases include `TRB_WRAP`, `TRB_TRIG`, `TRCEXTOUT0`, `TRCEXTOUT1`, `TRCEXTOUT2`, `TRCEXTOUT3`, `CTI_TRIGOUT4`, `CTI_TRIGOUT5`, `CTI_TRIGOUT6`, `CTI_TRIGOUT7`.
- Descriptive metadata: 10 entries carry `PublicDescription`; 0 entries carry `BriefDescription`.

## Control Flow
The JSON has no executable branches. Perf event generation reads each table entry, maps standard trace event names to generated event descriptors, and exposes them through `perf list` when the PMU model matches this CPU.
Entry order mainly affects generated table order and display order; event identity comes from `ArchStdEvent` or `EventName` plus any `EventCode`.

## Dependencies
- Depends on Arm architectural trace event names, CoreSight/trace hardware exposure, and perf pmu-events generation for the matching CPU model.
- Rows that use `ArchStdEvent` depend on the shared architectural event database for the final event code and description; rows with `EventCode` define model-specific selectors locally.

## Integration Points
- Integrated through `tools/perf/pmu-events` as part of the generated perf PMU event tables for Arm64 CPU model `neoverse-n3`.
- Consumed by perf list/stat/record front ends after CPU identification maps the running system to this model-specific event directory.
- Trace-facing events integrate with CoreSight/trace-related PMU exposure rather than ordinary cache or instruction-retirement profiling alone.

## Risks
- Trace and cross-trigger events depend on platform trace wiring and CoreSight availability, so an event name can be valid in the table while still unavailable or unobservable on a given board.
- CPU model matching is critical; using this table on a different Cortex/Neoverse generation can expose events that are absent, differently encoded, or differently interpreted.

## Test/Build Signals
- `python3 -m json.tool <file>` should parse the file without errors; malformed JSON blocks perf PMU table generation.
- Building `tools/perf` should regenerate pmu-events tables without schema warnings for this file.
- `perf list` on matching hardware should show the relevant event aliases/names, and `perf stat -e <event>` should either count or report a clear unsupported-event error from the kernel PMU layer.
- Cross-checking against Arm PMU documentation for this core is the substantive validation for event meaning, because JSON syntax alone cannot prove the hardware signal is correct.
