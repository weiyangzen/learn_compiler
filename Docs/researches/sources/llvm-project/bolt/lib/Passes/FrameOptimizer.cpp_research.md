# Research: sources/llvm-project/bolt/lib/Passes/FrameOptimizer.cpp

## Purpose
`FrameOptimizer.cpp` implements `FrameOptimizerPass`, the main stack-frame optimization driver. It removes redundant stack loads, optionally removes unused stack stores, and invokes shrink wrapping for callee-saved register saves/restores.

## Important APIs/Data Structures
- `FrameOptimizerPass::runOnFunctions(BinaryContext &BC)` orchestrates the pipeline.
- `removeUnnecessaryLoads` uses `StackAvailableExpressions` and `FrameAnalysis` annotations to replace loads from stack slots with available registers or immediates.
- `removeUnusedStores` uses `StackReachingUses` to delete stack stores with no reaching use.
- `performShrinkWrapping` constructs per-function `DataflowInfoManager` and `ShrinkWrapping`.
- Counters track redundant loads/stores, dynamic frequencies, register/immediate replacements, and deleted loads.

## Control Flow
The pass exits unless `-frame-opt` is enabled and the target is x86. It builds a call graph, constructs `FrameAnalysis`, then runs `RegAnalysis`. For each function with frame info, it honors `FOP_HOT` by requiring hot execution count, skips stack-arithmetic functions for load/store removal, and applies load removal plus optional store removal. It then runs shrink wrapping in parallel over scored functions, using unique allocator ids and joining any errors. Final statistics from FOP, frame analysis, and shrink wrapping are printed.

## Dependencies
The pass depends on `BinaryFunctionCallGraph`, `FrameAnalysis`, `RegAnalysis`, `DataflowInfoManager`, `ShrinkWrapping`, `StackAvailableExpressions`, `StackReachingUses`, target-specific `MCPlusBuilder` replacement APIs, and LLVM timers.

## Integration Points
This is the consumer of frame-access annotations produced by `FrameAnalysis`. It initializes many annotation indices before parallel shrink wrapping, ensuring safe target annotation access. It also records changed functions in `FuncsChanged`.

## Risks
- The pass hard-errors via `exit(1)` if enabled on non-x86.
- Load replacement depends on simple frame-index entries and skips pop instructions.
- Store deletion is experimental and option-gated.
- Analyses become invalid after mutations, so each transform must use data in the intended order.
- Shrink-wrapping errors are accumulated across parallel workers and returned.

## Test/Build Signals
Tests should include redundant load-to-register and load-to-immediate replacements, redundant-move deletion, store deletion gating, stack-arithmetic exclusions, hot-only filtering, shrink-wrapping annotation initialization, non-x86 rejection, and final statistics. Build coverage is through `LLVMBOLTPasses`.
