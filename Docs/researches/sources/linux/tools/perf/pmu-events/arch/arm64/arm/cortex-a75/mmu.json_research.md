# Research: sources/linux/tools/perf/pmu-events/arch/arm64/arm/cortex-a75/mmu.json

## Purpose
Defines MMU page-table-walk and translation-side PMU events specific to this Arm core. This file is scoped to `cortex-a75` and contributes the `mmu` table under the Arm64 Arm CPU PMU event hierarchy.

## Important APIs/Data Structures
- JSON shape: top-level array with 7 entries; schema keys seen here are `PublicDescription`, `EventCode`, `EventName`, `BriefDescription`.
- Event inventory: 7 implementation-defined named events in `EventName`; 7 explicit event selector codes in `EventCode`.
- Named implementation events include `MMU_PTW`, `MMU_PTW_ST1`, `MMU_PTW_ST2`, `MMU_PTW_LSU`, `MMU_PTW_ISIDE`, `MMU_PTW_PLD`, `MMU_PTW_CP15`.
- Descriptive metadata: 7 entries carry `PublicDescription`; 7 entries carry `BriefDescription`.

## Control Flow
This file has no imperative control flow. During the perf build, pmu-events tooling reads the JSON rows, validates their schema, and folds them into generated PMU event tables. At run time, CPU model matching selects this core directory, and perf exposes the rows as listable/selectable events for `perf stat`, `perf record`, and related commands.
Entry order mainly affects generated table order and display order; event identity comes from `ArchStdEvent` or `EventName` plus any `EventCode`.

## Dependencies
- Depends on the Linux perf pmu-events JSON schema, Arm architectural PMU event naming, this CPU model directory being selected by the Arm64 PMU map, and kernel/user-space support for programming the corresponding PMU counters.
- Rows that use `ArchStdEvent` depend on the shared architectural event database for the final event code and description; rows with `EventCode` define model-specific selectors locally.

## Integration Points
- Integrated through `tools/perf/pmu-events` as part of the generated perf PMU event tables for Arm64 CPU model `cortex-a75`.
- Consumed by perf list/stat/record front ends after CPU identification maps the running system to this model-specific event directory.
- These events are common inputs to higher-level cache, TLB, MPKI, and miss-ratio metrics in sibling `metrics.json` files.

## Risks
- The main risk is semantic drift between Arm documentation, kernel PMU support, and the JSON row: a wrong event name, selector, or description can produce plausible-looking perf output for the wrong hardware signal.
- CPU model matching is critical; using this table on a different Cortex/Neoverse generation can expose events that are absent, differently encoded, or differently interpreted.

## Test/Build Signals
- `python3 -m json.tool <file>` should parse the file without errors; malformed JSON blocks perf PMU table generation.
- Building `tools/perf` should regenerate pmu-events tables without schema warnings for this file.
- `perf list` on matching hardware should show the relevant event aliases/names, and `perf stat -e <event>` should either count or report a clear unsupported-event error from the kernel PMU layer.
- Cross-checking against Arm PMU documentation for this core is the substantive validation for event meaning, because JSON syntax alone cannot prove the hardware signal is correct.
