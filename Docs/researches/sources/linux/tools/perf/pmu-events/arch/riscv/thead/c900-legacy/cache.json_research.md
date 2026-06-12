# Research: sources/linux/tools/perf/pmu-events/arch/riscv/thead/c900-legacy/cache.json

## Purpose

This file provides 13 entries for thead/c900-legacy: RISC-V cache and TLB events for instruction cache, data cache, shared cache, and translation misses. The file is data, not executable code, and its purpose is to let Linux `perf` name this target's counters and metrics symbolically.

The cache table uses raw event records for L1 instruction cache access/miss, ITLB/DTLB miss, L2 cache read/write/access/miss, uncacheable access, writeback, and snoop events.

## Important APIs and Data Structures

The main data structure is a JSON array with 13 top-level item(s) and 13 resolved event record(s). The observed fields are `BriefDescription`, `EventCode`, `EventName`. Field coverage is `BriefDescription` on 13, `EventCode` on 13, `EventName` on 13.

Primary public identifiers in this file include `L1_ICACHE_ACCESS`, `L1_ICACHE_MISS`, `ITLB_MISS`, `DTLB_MISS`, `JTLB_MISS`, `L1_DCACHE_READ_ACCESS`, `L1_DCACHE_READ_MISS`, `L1_DCACHE_WRITE_ACCESS`, `L1_DCACHE_WRITE_MISS`, `LL_CACHE_READ_ACCESS`. Representative entries are `L1_ICACHE_ACCESS` (L1 instruction cache access), `L1_ICACHE_MISS` (L1 instruction cache miss), `ITLB_MISS` (I-UTLB miss), `DTLB_MISS` (D-UTLB miss), `JTLB_MISS` (JTLB miss), `L1_DCACHE_READ_ACCESS` (L1 data cache read access).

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

The immediate dependency is perf's pmu-events JSON parser and generated event-table pipeline. Semantically, the entries depend on the RISC-V perf PMU event-map generator, the target core PMU driver, and for firmware aliases the standard RISC-V SBI firmware event definitions.

The file also depends on JSON syntax remaining valid and on the surrounding model-map metadata selecting this directory only for compatible hardware. Event and metric names are effectively stable interfaces for users, scripts, and tests that invoke `perf stat` or inspect `perf list` output.

## Integration Points

These files integrate with RISC-V vendor/model pmu-events directories. Model-map selection chooses the correct directory for a core, while `ArchStdEvent` entries bind model tables to architecture-standard firmware counters. The report path mirrors the source path so generated research can be traced directly back to this source file.

Integration is mostly by convention: directory placement identifies the architecture and model family, field names identify whether records are raw events, standard-event references, or metrics, and perf's generated tables preserve those records for command-line selection. Any consumer that groups PMU events by file category will treat `cache.json` as the source of the cache counter family.

## Risks

Incorrect `EventCode` values would make perf program the wrong hardware counter while still showing a plausible symbolic name. Descriptions are user-facing discovery text; stale wording can mislead performance investigations even when the event code is correct.

Another practical risk is schema drift. These files are small enough that a JSON parse succeeds even when a field is semantically wrong, so validation needs to include key presence, duplicate-name checks, and runtime resolution against a matching PMU where possible.

## Test and Build Signals

Useful validation signals for this file are data and perf-generation oriented:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/riscv/thead/c900-legacy/cache.json` should parse successfully and report 13 top-level entries.
- The resolved record count is 13; expected identifier/code fields for this file are `EventName`, `EventCode`.
- Sample names to check in generated output are `L1_ICACHE_ACCESS`, `L1_ICACHE_MISS`, `ITLB_MISS`, `DTLB_MISS`, `JTLB_MISS`.
- A perf build that regenerates pmu-events should fail on malformed JSON, unsupported schema keys, duplicate event names, expression parse errors, or unresolved metric/event references.
- Runtime smoke testing on matching hardware should use `perf list` to confirm the names appear and `perf stat` with one or two representative selectors from this file to confirm the PMU accepts the encoding or metric expression.
