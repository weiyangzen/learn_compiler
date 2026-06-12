# Research: sources/linux/tools/perf/pmu-events/arch/s390/cf_z13/transaction.json

## Purpose

`cf_z13` `transaction.json` provides 15 entries for s390 derived transaction and memory-analysis metrics expressed as perf metric formulas over raw counter events. The file is data, not executable code, and its purpose is to let Linux `perf` name this target's counters and metrics symbolically.

Transaction files are metric tables, not raw event-code tables. Each entry has `MetricName`, `MetricExpr`, and `BriefDescription`; expressions use `has_event(...)` guards and combine raw counters into transaction, CPI, cache sourcing, TLB, and PTE miss ratios.

## Important APIs and Data Structures

The main data structure is a JSON array with 15 top-level item(s) and 15 resolved metric record(s). The observed fields are `BriefDescription`, `MetricExpr`, `MetricName`. Field coverage is `BriefDescription` on 15, `MetricExpr` on 15, `MetricName` on 15.

Primary public identifiers in this file include `transaction`, `cpi`, `prbstate`, `l1mp`, `l2p`, `l3p`, `l4lp`, `l4rp`, `memp`, `finite_cpi`. Representative entries are `transaction` (Transaction count), `cpi` (Cycles per Instruction), `prbstate` (Problem State Instruction Ratio), `l1mp` (Level One Miss per 100 Instructions), `l2p` (Percentage sourced from Level 2 cache), `l3p` (Percentage sourced from Level 3 on same chip cache).

The fields act as a small API contract with perf: identifier fields (`EventName`, `MetricName`, or `ArchStdEvent`) provide the user-visible selector, `MetricExpr` provides the hardware encoding, standard-event link, or expression body, and description fields provide `perf list` documentation.

## Control Flow

There is no local executable control flow. The control flow is data-driven:

1. The perf pmu-events build tooling reads this JSON with the rest of the target architecture event tables.
2. The parsed records are validated against the expected event or metric schema.
3. Generated perf tables carry the names, codes, units, descriptions, and expressions into the `perf` binary.
4. At runtime, perf selects the table for matching hardware and resolves requested events or metrics by name.
5. Metric evaluation then computes the formula from collected raw counters.

Perf parses the metric records, registers each `MetricName`, resolves `MetricExpr` references when a metric is requested, schedules the underlying events, then evaluates the arithmetic and conditional guards over collected counts.

## Dependencies

The immediate dependency is perf's pmu-events JSON parser and generated event-table pipeline. Semantically, the entries depend on the s390 CPU-measurement counter facility schema, the matching counter-set availability on the processor generation, and perf metric/event expression support. The metric expressions depend on referenced raw counter names such as `CPU_CYCLES`, `INSTRUCTIONS`, transaction counters, cache-source counters, and TLB/PTE counters being present for the active machine generation.

The file also depends on JSON syntax remaining valid and on the surrounding model-map metadata selecting this directory only for compatible hardware. Event and metric names are effectively stable interfaces for users, scripts, and tests that invoke `perf stat` or inspect `perf list` output.

## Integration Points

These files integrate with s390 counter-set and PAI event maps. Raw event tables are selected by machine generation and unit, while transaction metric files compose raw counters into higher-level `perf stat -M` metrics. The report path mirrors the source path so generated research can be traced directly back to this source file.

Integration is mostly by convention: directory placement identifies the architecture and model family, field names identify whether records are raw events, standard-event references, or metrics, and perf's generated tables preserve those records for command-line selection. Any consumer that groups PMU events by file category will treat `transaction.json` as the source of the transaction counter family.

## Risks

Metric formulas can fail or produce misleading zeros if referenced raw events are renamed, unavailable, or guarded by an incorrect `has_event(...)` condition. Descriptions are user-facing discovery text; stale wording can mislead performance investigations even when the event code is correct. Generation-specific availability matters: copying entries across processor levels without matching hardware support can expose counters that cannot be collected.

Another practical risk is schema drift. These files are small enough that a JSON parse succeeds even when a field is semantically wrong, so validation needs to include key presence, duplicate-name checks, and runtime resolution against a matching PMU where possible.

## Test and Build Signals

Useful validation signals for this file are data and perf-generation oriented:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/s390/cf_z13/transaction.json` should parse successfully and report 15 top-level entries.
- The resolved record count is 15; expected identifier/code fields for this file are `MetricName`, `MetricExpr`.
- Sample names to check in generated output are `transaction`, `cpi`, `prbstate`, `l1mp`, `l2p`.
- A perf build that regenerates pmu-events should fail on malformed JSON, unsupported schema keys, duplicate event names, expression parse errors, or unresolved metric/event references.
- Runtime smoke testing on matching hardware should use `perf list` to confirm the names appear and `perf stat` with one or two representative selectors from this file to confirm the PMU accepts the encoding or metric expression.
