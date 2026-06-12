# Research: sources/llvm-project/flang/include/flang/Tools/CrossToolHelpers.h

## Purpose
Provides helper types shared across Flang tools for configuring MLIR-to-LLVM pass pipelines and translating Flang language options into MLIR OpenMP offload options.

## Important APIs/Data Structures
`FlangEPCallBacks` stores and invokes extension-point callbacks for early FIR optimization, FIR inliner, and late FIR optimization. `MLIRToLLVMPassPipelineConfig` aggregates optimization level, stack arrays, trampoline, underscoring, loop versioning, alias analysis, debug/frame-pointer state, vscale, fast-math flags, profiling, OpenMP, instrumentation, complex division policy, DWARF fields, and `FPMaxminBehavior`. `makeOffloadModuleOpts` builds `mlir::omp::OffloadModuleOpts` from `LangOptions`.

## Control Flow
Callback registration pushes functions into `SmallVector`s; invocation loops call each callback with pass manager and optimization level. The config constructor copies relevant frontend/codegen/math options and derives `UnsafeFPMath`.

## Dependencies
Depends on Flang frontend/codegen options, support options, MLIR OpenMP/Builtin/Pass APIs, LLVM debug options and optimization levels.

## Integration Points
Used by tool drivers such as `bbc`/`flang` to assemble pass pipelines and OpenMP offload module attributes consistently.

## Risks
Option propagation must stay synchronized with frontend option definitions. Derived fast-math combinations affect numerical semantics. Callback order can affect optimization results.

## Test/Build Signals
Pipeline tests should verify flags appear in generated MLIR/LLVM IR, callbacks are invoked, OpenMP offload options match `LangOptions`, and debug/profiling/instrumentation settings propagate.
