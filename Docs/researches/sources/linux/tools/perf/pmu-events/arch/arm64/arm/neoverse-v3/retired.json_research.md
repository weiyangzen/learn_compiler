# Research: sources/linux/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/retired.json

## Purpose
This source file is a perf PMU event-table fragment for the Arm Neoverse V3 core PMU. It documents architecturally retired instruction, branch, and system-register activity and contributes 24 JSON object(s) to the Arm64 pmu-events database.
The primary entries covered here are `SW_INCR`, `INST_RETIRED`, `CID_WRITE_RETIRED`, `BR_IMMED_RETIRED`, `BR_RETURN_RETIRED`, `TTBR_WRITE_RETIRED`, `BR_RETIRED`, `BR_MIS_PRED_RETIRED`, `OP_RETIRED`, `BR_INDNR_TAKEN_RETIRED`, `BR_IMMED_PRED_RETIRED`, `BR_IMMED_MIS_PRED_RETIRED`, `BR_IND_PRED_RETIRED`, `BR_IND_MIS_PRED_RETIRED`, and 10 more.

## Important APIs/Data Structures
- The file is a top-level JSON array; each object uses the schema keys `ArchStdEvent`, `PublicDescription`.
- `ArchStdEvent` is the dominant data structure in this file. It references standard Arm event identifiers such as `SW_INCR`, `INST_RETIRED`, `CID_WRITE_RETIRED`, `BR_IMMED_RETIRED`, `BR_RETURN_RETIRED`, `TTBR_WRITE_RETIRED`, `BR_RETIRED`, `BR_MIS_PRED_RETIRED`, `OP_RETIRED`, `BR_INDNR_TAKEN_RETIRED`, `BR_IMMED_PRED_RETIRED`, `BR_IMMED_MIS_PRED_RETIRED`, `BR_IND_PRED_RETIRED`, `BR_IND_MIS_PRED_RETIRED`, `BR_RETURN_PRED_RETIRED`, `BR_RETURN_MIS_PRED_RETIRED`, and 8 more and lets the generator import canonical codes/descriptions.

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
