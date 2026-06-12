# Research: sources/linux/tools/perf/pmu-events/arch/powerpc/power9/translation.json

## Purpose

This file provides 45 entries for power9: POWER9 event translation table entries that expose raw PMU event names and codes for cycles, overflow, memory-source translation, completion, LSU, and floating-point activity. The file is data, not executable code, and its purpose is to let Linux `perf` name this target's counters and metrics symbolically.

The table is a flat array of raw POWER9 events. It includes base counters such as `PM_CYC`, PMC overflow, data/instruction source translation events, LSU completion, store conditional failure, and completion-stall families.

## Important APIs and Data Structures

The main data structure is a JSON array with 45 top-level item(s) and 45 resolved event record(s). The observed fields are `BriefDescription`, `EventCode`, `EventName`. Field coverage is `BriefDescription` on 45, `EventCode` on 45, `EventName` on 45.

Primary public identifiers in this file include `PM_CYC`, `PM_PMC2_OVERFLOW`, `PM_DATA_FROM_L21_SHR`, `PM_DP_QP_FLOP_CMPL`, `PM_DPTEG_FROM_DMEM`, `PM_ST_FIN`, `PM_IPTEG_FROM_RL2L3_SHR`, `PM_MRK_LSU_FIN`, `PM_CMPLU_STALL_VFXU`, `PM_LSU_FIN`. Representative entries are `PM_CYC` (Processor cycles), `PM_PMC2_OVERFLOW` (Overflow from counter 2), `PM_DATA_FROM_L21_SHR` (The processor's data cache was reloaded with Shared (S) data from another core's L2 on the same chip due to a demand load), `PM_DP_QP_FLOP_CMPL` (Double-Precion or Quad-Precision instruction completed), `PM_DPTEG_FROM_DMEM` (A Page Table Entry was loaded into the TLB from another chip's memory on the same Node or Group (Distant) due to a data side request. When using Radix Page Translation, this count excludes PDE reloads. Only PTE reloads are included), `PM_ST_FIN` (Store finish count. Includes speculative activity).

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

Integration is mostly by convention: directory placement identifies the architecture and model family, field names identify whether records are raw events, standard-event references, or metrics, and perf's generated tables preserve those records for command-line selection. Any consumer that groups PMU events by file category will treat `translation.json` as the source of the translation counter family.

## Risks

Incorrect `EventCode` values would make perf program the wrong hardware counter while still showing a plausible symbolic name. Descriptions are user-facing discovery text; stale wording can mislead performance investigations even when the event code is correct.

Another practical risk is schema drift. These files are small enough that a JSON parse succeeds even when a field is semantically wrong, so validation needs to include key presence, duplicate-name checks, and runtime resolution against a matching PMU where possible.

## Test and Build Signals

Useful validation signals for this file are data and perf-generation oriented:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/powerpc/power9/translation.json` should parse successfully and report 45 top-level entries.
- The resolved record count is 45; expected identifier/code fields for this file are `EventName`, `EventCode`.
- Sample names to check in generated output are `PM_CYC`, `PM_PMC2_OVERFLOW`, `PM_DATA_FROM_L21_SHR`, `PM_DP_QP_FLOP_CMPL`, `PM_DPTEG_FROM_DMEM`.
- A perf build that regenerates pmu-events should fail on malformed JSON, unsupported schema keys, duplicate event names, expression parse errors, or unresolved metric/event references.
- Runtime smoke testing on matching hardware should use `perf list` to confirm the names appear and `perf stat` with one or two representative selectors from this file to confirm the PMU accepts the encoding or metric expression.
