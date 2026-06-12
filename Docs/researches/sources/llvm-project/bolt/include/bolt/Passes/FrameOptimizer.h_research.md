# Research: sources/llvm-project/bolt/include/bolt/Passes/FrameOptimizer.h

## Purpose
Declares the frame optimizer pass that removes redundant stack loads/stores and delegates callee-saved spill movement to shrink wrapping. Its goal is lower instruction count and reduced hot-block I-cache pressure from avoidable frame traffic.

## Important APIs/Data Structures
`FrameOptimizerPass` derives from `BinaryFunctionPass` and tracks counters for redundant loads/stores, dynamic frequencies, loads changed to registers/immediates, deleted loads, and changed functions. Private helpers perform load removal, unused-store deletion, and shrink wrapping.

## Control Flow
`runOnFunctions()` builds or consumes register/frame analyses, then runs per-function redundant load and store optimization. It follows the analysis chain described in the header: frame analysis, stack available expressions for redundant loads, stack reaching uses for unused stores, then shrink wrapping.

## Dependencies
Depends on `RegAnalysis`, `FrameAnalysis`, `StackAvailableExpressions`, `StackReachingUses`, `ShrinkWrapping`, and BOLT mutation APIs through `BinaryPasses.h`.

## Integration Points
Consumes metadata from `FrameAnalysis` and register clobber information from `RegAnalysis`. It marks changed functions for conditional printing and coordinates with shrink wrapping for callee-saved register spill movement.

## Risks
This pass edits stack memory operations, so alias-analysis conservatism is critical. Bad frame-index metadata or register clobber sets can turn live memory values into incorrect register/immediate replacements or delete stores that are later consumed.

## Test/Build Signals
Expected signals are nonzero redundant load/store stats on suitable inputs, changed functions printed only when modified, preserved behavior in tests with calls and stack arguments, and no frame-analysis failure assertions during optimization.
