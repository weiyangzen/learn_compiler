# Research: sources/llvm-project/bolt/include/bolt/Passes/JTFootprintReduction.h

## Purpose
Declares a jump-table footprint reduction pass. It analyzes jump-table-producing code and tries to reduce code or data footprint around jump table dispatches using dataflow information.

## Important APIs/Data Structures
`JTFootprintReduction` derives from `BinaryFunctionPass`, tracks changed functions, and declares helpers `checkOpportunities()` and `optimizeFunction()` that take `DataflowInfoManager`. It likely uses reaching/dominator information through that manager.

## Control Flow
`runOnFunctions()` creates or obtains dataflow information, scans each function for opportunities, then applies optimized rewrites to functions that pass its safety checks. Changed functions are tracked for conditional printing.

## Dependencies
Depends on `BinaryPasses.h`, `DataflowInfoManager`, jump-table metadata available from BOLT core, and target instruction helpers for recognizing dispatch patterns.

## Integration Points
Sits after CFG and jump-table reconstruction and before final layout/emission. It consumes cached dataflow analyses and invalidates/recomputes them as needed after changing functions.

## Risks
Jump-table transformations are correctness-sensitive because index calculation, bounds checks, and target tables are tightly coupled. Dataflow information must reflect current CFG and instruction state.

## Test/Build Signals
Signals include changed-function dumps only for optimized dispatches, reduced jump-table or dispatch footprint metrics, and preserved switch/jump-table behavior in execution tests.
