# Research: sources/linux/tools/perf/pmu-events/arch/riscv/riscv-sbi-firmware.json

## Purpose

This file provides 22 entries for riscv: The architecture-wide RISC-V SBI firmware event table with explicit configuration codes and descriptions for firmware traps and SBI operations. The file is data, not executable code, and its purpose is to let Linux `perf` name this target's counters and metrics symbolically.

This table defines standard firmware counters with `ConfigCode` values in the SBI firmware range, covering misaligned/access traps, illegal instructions, timer programming, IPI, fence, sfence, and SBI call activity.

## Important APIs and Data Structures

The main data structure is a JSON array with 22 top-level item(s) and 22 resolved event record(s). The observed fields are `BriefDescription`, `ConfigCode`, `EventName`, `PublicDescription`. Field coverage is `BriefDescription` on 22, `ConfigCode` on 22, `EventName` on 22, `PublicDescription` on 22.

Primary public identifiers in this file include `FW_MISALIGNED_LOAD`, `FW_MISALIGNED_STORE`, `FW_ACCESS_LOAD`, `FW_ACCESS_STORE`, `FW_ILLEGAL_INSN`, `FW_SET_TIMER`, `FW_IPI_SENT`, `FW_IPI_RECEIVED`, `FW_FENCE_I_SENT`, `FW_FENCE_I_RECEIVED`. Representative entries are `FW_MISALIGNED_LOAD` (Misaligned load trap event), `FW_MISALIGNED_STORE` (Misaligned store trap event), `FW_ACCESS_LOAD` (Load access trap event), `FW_ACCESS_STORE` (Store access trap event), `FW_ILLEGAL_INSN` (Illegal instruction trap event), `FW_SET_TIMER` (Set timer event).

The fields act as a small API contract with perf: identifier fields (`EventName`, `MetricName`, or `ArchStdEvent`) provide the user-visible selector, `ConfigCode` provides the hardware encoding, standard-event link, or expression body, and description fields provide `perf list` documentation.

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

Integration is mostly by convention: directory placement identifies the architecture and model family, field names identify whether records are raw events, standard-event references, or metrics, and perf's generated tables preserve those records for command-line selection. Any consumer that groups PMU events by file category will treat `riscv-sbi-firmware.json` as the source of the riscv-sbi-firmware counter family.

## Risks

Incorrect `ConfigCode` values would make perf program the wrong hardware counter while still showing a plausible symbolic name. Descriptions are user-facing discovery text; stale wording can mislead performance investigations even when the event code is correct.

Another practical risk is schema drift. These files are small enough that a JSON parse succeeds even when a field is semantically wrong, so validation needs to include key presence, duplicate-name checks, and runtime resolution against a matching PMU where possible.

## Test and Build Signals

Useful validation signals for this file are data and perf-generation oriented:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/riscv/riscv-sbi-firmware.json` should parse successfully and report 22 top-level entries.
- The resolved record count is 22; expected identifier/code fields for this file are `EventName`, `ConfigCode`.
- Sample names to check in generated output are `FW_MISALIGNED_LOAD`, `FW_MISALIGNED_STORE`, `FW_ACCESS_LOAD`, `FW_ACCESS_STORE`, `FW_ILLEGAL_INSN`.
- A perf build that regenerates pmu-events should fail on malformed JSON, unsupported schema keys, duplicate event names, expression parse errors, or unresolved metric/event references.
- Runtime smoke testing on matching hardware should use `perf list` to confirm the names appear and `perf stat` with one or two representative selectors from this file to confirm the PMU accepts the encoding or metric expression.
