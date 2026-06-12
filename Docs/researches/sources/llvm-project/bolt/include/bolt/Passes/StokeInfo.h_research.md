# Research: sources/llvm-project/bolt/include/bolt/Passes/StokeInfo.h

## Purpose
Declares a pass that extracts per-function metadata needed to drive the external Stoke optimizer. It filters functions by structural constraints and emits CSV-style data such as register inputs/outputs and memory effects.

## Important APIs/Data Structures
`StokeFuncInfo` stores function name, offsets, sizes, instruction/block counts, loop metrics, hot/total size, score, call/memory/RIP flags, omitted status, and `DefIn`/`LiveOut` register sets. `StokeInfo` stores default def-in/live-out masks and register count.

## Control Flow
`runOnFunctions()` computes dataflow/register analyses, checks each function with `checkFunction()`, inspects instructions with `checkInstr()`, fills `StokeFuncInfo`, and prints CSV headers/data through the struct helpers.

## Dependencies
Depends on `BinaryPasses.h`, `DataflowInfoManager`, `RegAnalysis`, C++ file streams, loop/profile information, and register naming.

## Integration Points
Bridges BOLT analysis results to external Python scripts and Stoke configuration generation. It does not optimize directly; it produces metadata for later tooling.

## Risks
CSV output contains sets encoded as strings, so consumers depend on stable formatting. Function eligibility is conservative; missing a disqualifying instruction could send unsupported code to Stoke.

## Test/Build Signals
Signals include CSV files with the documented header, omitted flags for unsupported functions, correct def-in/live-out register sets, and stable scores/loop metrics for known inputs.
