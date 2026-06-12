# Research: sources/linux/tools/perf/pmu-events/arch/s390/cf_z10/basic.json

## Purpose

`cf_z10` `basic.json` provides 12 entries for s390 CPU-measurement basic counter-set events for cycles, instructions, L1 directory writes, cache penalties, and problem-state instruction accounting. The file is data, not executable code, and its purpose is to let Linux `perf` name this target's counters and metrics symbolically.

Basic counter-set tables include `Unit: CPU-M-CF` events with names such as `CPU_CYCLES`, `INSTRUCTIONS`, `L1I_DIR_WRITES`, `L1D_DIR_WRITES`, penalty cycles, and problem-state instructions where supported.

## Important APIs and Data Structures

The main data structure is a JSON array with 12 top-level item(s) and 12 resolved event record(s). The observed fields are `BriefDescription`, `EventCode`, `EventName`, `PublicDescription`, `Unit`. Field coverage is `BriefDescription` on 12, `EventCode` on 12, `EventName` on 12, `PublicDescription` on 12, `Unit` on 12.

Primary public identifiers in this file include `CPU_CYCLES`, `INSTRUCTIONS`, `L1I_DIR_WRITES`, `L1I_PENALTY_CYCLES`, `L1D_DIR_WRITES`, `L1D_PENALTY_CYCLES`, `PROBLEM_STATE_CPU_CYCLES`, `PROBLEM_STATE_INSTRUCTIONS`, `PROBLEM_STATE_L1I_DIR_WRITES`, `PROBLEM_STATE_L1I_PENALTY_CYCLES`. Representative entries are `CPU_CYCLES` (Cycle Count), `INSTRUCTIONS` (Instruction Count), `L1I_DIR_WRITES` (Level-1 I-Cache Directory Write Count), `L1I_PENALTY_CYCLES` (Level-1 I-Cache Penalty Cycle Count), `L1D_DIR_WRITES` (Level-1 D-Cache Directory Write Count), `L1D_PENALTY_CYCLES` (Level-1 D-Cache Penalty Cycle Count).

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

The immediate dependency is perf's pmu-events JSON parser and generated event-table pipeline. Semantically, the entries depend on the s390 CPU-measurement counter facility schema, the matching counter-set availability on the processor generation, and perf metric/event expression support. The `Unit` field binds these entries to perf PMU units: `CPU-M-CF`.

The file also depends on JSON syntax remaining valid and on the surrounding model-map metadata selecting this directory only for compatible hardware. Event and metric names are effectively stable interfaces for users, scripts, and tests that invoke `perf stat` or inspect `perf list` output.

## Integration Points

These files integrate with s390 counter-set and PAI event maps. Raw event tables are selected by machine generation and unit, while transaction metric files compose raw counters into higher-level `perf stat -M` metrics. The report path mirrors the source path so generated research can be traced directly back to this source file.

Integration is mostly by convention: directory placement identifies the architecture and model family, field names identify whether records are raw events, standard-event references, or metrics, and perf's generated tables preserve those records for command-line selection. Any consumer that groups PMU events by file category will treat `basic.json` as the source of the basic counter family.

## Risks

Incorrect `EventCode` values would make perf program the wrong hardware counter while still showing a plausible symbolic name. Descriptions are user-facing discovery text; stale wording can mislead performance investigations even when the event code is correct.

Another practical risk is schema drift. These files are small enough that a JSON parse succeeds even when a field is semantically wrong, so validation needs to include key presence, duplicate-name checks, and runtime resolution against a matching PMU where possible.

## Test and Build Signals

Useful validation signals for this file are data and perf-generation oriented:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/s390/cf_z10/basic.json` should parse successfully and report 12 top-level entries.
- The resolved record count is 12; expected identifier/code fields for this file are `EventName`, `EventCode`.
- Sample names to check in generated output are `CPU_CYCLES`, `INSTRUCTIONS`, `L1I_DIR_WRITES`, `L1I_PENALTY_CYCLES`, `L1D_DIR_WRITES`.
- A perf build that regenerates pmu-events should fail on malformed JSON, unsupported schema keys, duplicate event names, expression parse errors, or unresolved metric/event references.
- Runtime smoke testing on matching hardware should use `perf list` to confirm the names appear and `perf stat` with one or two representative selectors from this file to confirm the PMU accepts the encoding or metric expression.
