# Research: sources/linux/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/spec_operation.json

## Purpose
This source file is a perf PMU event-table fragment for the Arm Neoverse V3 core PMU. It documents speculatively executed instruction classes before retirement and contributes 31 JSON object(s) to the Arm64 pmu-events database.
The primary entries covered here are `BR_MIS_PRED`, `BR_PRED`, `INST_SPEC`, `OP_SPEC`, `UNALIGNED_LD_SPEC`, `UNALIGNED_ST_SPEC`, `UNALIGNED_LDST_SPEC`, `LDREX_SPEC`, `STREX_PASS_SPEC`, `STREX_FAIL_SPEC`, `STREX_SPEC`, `LD_SPEC`, `ST_SPEC`, `LDST_SPEC`, and 17 more.

## Important APIs/Data Structures
- The file is a top-level JSON array; each object uses the schema keys `ArchStdEvent`, `PublicDescription`.
- `ArchStdEvent` is the dominant data structure in this file. It references standard Arm event identifiers such as `BR_MIS_PRED`, `BR_PRED`, `INST_SPEC`, `OP_SPEC`, `UNALIGNED_LD_SPEC`, `UNALIGNED_ST_SPEC`, `UNALIGNED_LDST_SPEC`, `LDREX_SPEC`, `STREX_PASS_SPEC`, `STREX_FAIL_SPEC`, `STREX_SPEC`, `LD_SPEC`, `ST_SPEC`, `LDST_SPEC`, `DP_SPEC`, `ASE_SPEC`, and 15 more and lets the generator import canonical codes/descriptions.

## Control Flow
There is no executable control flow in this JSON file. The effective flow is data driven: perf tooling parses the array, validates object fields, resolves any architectural aliases, and emits event or metric records into the generated PMU lookup tables.
For `ArchStdEvent` entries, the generator resolves the alias first; runtime behavior is the same as for the canonical raw event record imported from the shared catalog.

## Dependencies
- perf pmu-events JSON ingestion expects the top-level array of event/metric objects.
- `ArchStdEvent` entries depend on the common Arm architectural event catalog for canonical codes and names.

## Integration Points
Perf folds this table into the Arm64 PMU event map for the matching CPU implementation. Entries referenced by `ArchStdEvent` are resolved during pmu-events generation, while raw records are emitted directly into the generated perf event database.

## Risks
- `ArchStdEvent` aliases depend on the shared perf event dictionary; stale or renamed aliases break lookup even when this JSON parses.

## Test/Build Signals
- JSON parse success is the first signal; this file loaded as a top-level array during this research pass.
- A perf pmu-events build should regenerate the event database without schema errors, unknown architectural aliases, duplicate names, or unresolved metric inputs.
- Alias-focused validation should confirm that every `ArchStdEvent` in this file resolves through the shared Arm event catalog used by the generator.
