# Research: sources/linux/tools/perf/pmu-events/arch/powerpc/power9/pmc.json

## Purpose

This file provides 23 entries for power9: POWER9 raw performance monitor counter events for branch behavior, marked data-cache activity, load/store thresholds, and POWER9-specific PMU conditions. The file is data, not executable code, and its purpose is to let Linux `perf` name this target's counters and metrics symbolically.

The table is a flat array of `{EventName, EventCode, BriefDescription}` records. The selected events include branch bias (`PM_BR_2PATH`), marked cache reload/source events, load/store threshold events, and PMC overflow/threshold exception conditions.

## Important APIs and Data Structures

The main data structure is a JSON array with 23 top-level item(s) and 23 resolved event record(s). The observed fields are `BriefDescription`, `EventCode`, `EventName`. Field coverage is `BriefDescription` on 23, `EventCode` on 23, `EventName` on 23.

Primary public identifiers in this file include `PM_BR_2PATH`, `PM_MEM_LOC_THRESH_LSU_HIGH`, `PM_MRK_DCACHE_RELOAD_INTV`, `PM_MRK_DPTEG_FROM_DL2L3_MOD`, `PM_THRESH_EXC_64`, `PM_DPTEG_FROM_L3MISS`, `PM_SYS_PUMP_MPRED_RTY`, `PM_MRK_DPTEG_FROM_L2MISS`, `PM_CMPLU_STALL_BRU`, `PM_4FLOP_CMPL`. Representative entries are `PM_BR_2PATH` (Branches that are not strongly biased), `PM_MEM_LOC_THRESH_LSU_HIGH` (Local memory above threshold for LSU medium), `PM_MRK_DCACHE_RELOAD_INTV` (Combined Intervention event), `PM_MRK_DPTEG_FROM_DL2L3_MOD` (A Page Table Entry was loaded into the TLB with Modified (M) data from another chip's L2 or L3 on a different Node or Group (Distant), as this chip due to a marked data side request. When using Radix Page Translation, this count excludes PDE reloads. Only PTE reloads are included), `PM_THRESH_EXC_64` (Threshold counter exceeded a value of 64), `PM_DPTEG_FROM_L3MISS` (A Page Table Entry was loaded into the TLB from a location other than the local core's L3 due to a data side request. When using Radix Page Translation, this count excludes PDE reloads. Only PTE reloads are included).

The fields act as a small API contract with perf: identifier fields (`EventName`, `MetricName`, or `ArchStdEvent`) provide the user-visible selector, `EventCode` provides the hardware encoding, standard-event link, or expression body, and description fields provide `perf list` documentation.

## Control Flow

There is no local executable control flow. The control flow is data-driven:

1. The perf pmu-events build tooling reads this JSON with the rest of the target architecture event tables.
2. The parsed records are validated against the expected event or metric schema.
3. Generated perf tables carry the names, codes, units, descriptions, and expressions into the `perf` binary.
4. At runtime, perf selects the table for matching hardware and resolves requested events or metrics by name.
5. Event collection then programs the PMU with the stored encoding and reports counts under the symbolic name.

Perf parses the JSON array during pmu-events table generation, emits generated C data for the target map, matches the map to hardware at runtime, and exposes each symbolic event through `perf list` and event selection.

## Dependencies

The immediate dependency is perf's pmu-events JSON parser and generated event-table pipeline. Semantically, the entries depend on the POWER9 PMU encoding contract used by perf event aliases for PowerPC hardware.

The file also depends on JSON syntax remaining valid and on the surrounding model-map metadata selecting this directory only for compatible hardware. Event and metric names are effectively stable interfaces for users, scripts, and tests that invoke `perf stat` or inspect `perf list` output.

## Integration Points

These files integrate with the PowerPC POWER9 pmu-events map so `perf list` and `perf stat -e <event>` can expose symbolic POWER9 event names rather than requiring raw encodings. The report path mirrors the source path so generated research can be traced directly back to this source file.

Integration is mostly by convention: directory placement identifies the architecture and model family, field names identify whether records are raw events, standard-event references, or metrics, and perf's generated tables preserve those records for command-line selection. Any consumer that groups PMU events by file category will treat `pmc.json` as the source of the pmc counter family.

## Risks

Incorrect `EventCode` values would make perf program the wrong hardware counter while still showing a plausible symbolic name. Descriptions are user-facing discovery text; stale wording can mislead performance investigations even when the event code is correct.

Another practical risk is schema drift. These files are small enough that a JSON parse succeeds even when a field is semantically wrong, so validation needs to include key presence, duplicate-name checks, and runtime resolution against a matching PMU where possible.

## Test and Build Signals

Useful validation signals for this file are data and perf-generation oriented:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/powerpc/power9/pmc.json` should parse successfully and report 23 top-level entries.
- The resolved record count is 23; expected identifier/code fields for this file are `EventName`, `EventCode`.
- Sample names to check in generated output are `PM_BR_2PATH`, `PM_MEM_LOC_THRESH_LSU_HIGH`, `PM_MRK_DCACHE_RELOAD_INTV`, `PM_MRK_DPTEG_FROM_DL2L3_MOD`, `PM_THRESH_EXC_64`.
- A perf build that regenerates pmu-events should fail on malformed JSON, unsupported schema keys, duplicate event names, expression parse errors, or unresolved metric/event references.
- Runtime smoke testing on matching hardware should use `perf list` to confirm the names appear and `perf stat` with one or two representative selectors from this file to confirm the PMU accepts the encoding or metric expression.
