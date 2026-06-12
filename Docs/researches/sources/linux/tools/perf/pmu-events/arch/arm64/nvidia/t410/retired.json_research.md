# Research: sources/linux/tools/perf/pmu-events/arch/arm64/nvidia/t410/retired.json

## Purpose
This file defines 23 NVIDIA T410 retired-instruction PMU events. The table focuses on architecturally completed work, especially instruction retirement, branch retirement, branch prediction outcomes, and system-register write retirement.

## Important APIs/data structures
The JSON array uses `ArchStdEvent` and `PublicDescription` fields for each entry. Important event aliases include `INST_RETIRED`, `CID_WRITE_RETIRED`, `TTBR_WRITE_RETIRED`, `BR_RETIRED`, `BR_MIS_PRED_RETIRED`, `OP_RETIRED`, `BR_IND_RETIRED`, and several predicted/mispredicted immediate, indirect, return, taken, and skip branch variants.

## Control flow
The perf pmu-events generator reads this architecture-standard event list with the rest of the T410 directory. Generated tables let perf resolve retired-event names to the standard Arm event definitions, after which perf programs the PMU and reports counts for completed architectural operations.

## Dependencies
The entries depend on perf's Arm64 architectural standard event catalog because the file does not carry local `EventCode` values. It also depends on the NVIDIA T410 CPU mapping that selects this event directory for compatible hardware.

## Integration points
The file complements `spec_operation.json`, which describes speculatively executed operations, and `stall.json`, which describes pipeline slots/cycles where useful retirement is blocked. The retired event names are likely inputs to higher-level perf metrics or user analysis scripts that compare completed operations against speculation and stall counters.

## Risks
Because these entries are standard-event aliases, missing or renamed `ArchStdEvent` identifiers in perf's shared Arm definitions would break resolution. Branch categories are fine-grained and easy to confuse, so descriptions need to remain aligned with Arm semantics and NVIDIA support.

## Test/build signals
Signals include JSON schema validation, pmu-events generation without unknown `ArchStdEvent` references, and `perf list` showing the retired branch and instruction events. Runtime smoke tests can compare `INST_RETIRED` and `OP_RETIRED` availability on T410-class Arm64 hardware.
