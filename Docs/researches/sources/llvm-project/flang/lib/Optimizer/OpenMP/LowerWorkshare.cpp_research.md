# Research: sources/llvm-project/flang/lib/Optimizer/OpenMP/LowerWorkshare.cpp

## Purpose

`LowerWorkshare.cpp` implements the Flang OpenMP pass that lowers `omp.workshare` regions into explicit `omp.single` regions and `omp.wsloop` worksharing loops. It also exposes `flangomp::shouldUseWorkshareLowering()`, which lets earlier lowering stages decide whether a statement inside an `omp.workshare` should be wrapped in `omp.workshare.loop_wrapper`.

## Important APIs and Data Structures

- `shouldUseWorkshareLowering(Operation *)` rejects operations outside workshare, nested in `omp.critical`, `omp.parallel`, or `omp.single`, and workshare regions with multiple blocks.
- `lowerWorkshare(omp::WorkshareOp, DominanceInfo &)` is the main transformation entry.
- `SingleRegion` records a contiguous range of operations that must run under `omp.single` unless all operations are safe to parallelize.
- Helpers include `mustParallelizeOp()`, `isOpenMPThreadLocalMemory()`, `isSafeToParallelize()`, `isTransitivelyUsedOutside()`, `createCopyFunc()`, `parallelizeRegion()`, and `cleanupBlock()`.
- The pass class is `LowerWorksharePass`, generated from `LowerWorkshareBase`.

## Control Flow

The pass walks every `omp.workshare`. Single-block regions are cloned into a temporary workshare op, split into parallelizable workshare-loop segments and sequential segments, then inlined back into the parent block. Sequential segments become `omp.single` unless all contained operations can safely execute on every thread. Values produced by a single region and used later are broadcast through temporary `fir.alloca` storage and OpenMP `copyprivate` copy functions. `omp.workshare.loop_wrapper` becomes `omp.wsloop`, and nested operations containing wrappers are recursively parallelized.

For unsupported multi-block workshare regions, the pass warns and serializes the whole region as an `omp.single`.

## Dependencies

This pass depends on FIR/HLFIR ops, FIR alias analysis, FIR builders, OpenMP dialect ops and clause operands, MLIR dominance, IR mapping, loop-like interfaces, memory effects, pattern utilities, and LLVM iterator helpers. It relies on OpenMP block-argument interfaces to recognize private/reduction storage.

## Integration Points

The HLFIR-to-FIR pipeline runs `createLowerWorkshare()` when OpenMP is enabled. Earlier lowering emits `omp.workshare.loop_wrapper` according to `shouldUseWorkshareLowering()`. The output feeds later OpenMP lowering and code generation as ordinary `omp.single`, `omp.wsloop`, barriers, and FIR memory operations.

## Risks

The safety analysis is deliberately conservative and best-effort. Incorrectly classifying memory writes as safe could introduce races, while under-classification serializes too much work. Copyprivate handling depends on correct transitive-use detection and dominance checks. Loop-like parent handling suppresses `nowait` to preserve synchronization; changing it can expose shared runtime calls to overlapping iterations. Multi-block workshare support is incomplete and falls back to serialization.

## Test and Build Signals

Build signals include successful compilation of Flang OpenMP transforms and registration of the generated pass. Runtime/test signals should cover workshare assignments, nested workshare/parallel/single/critical constructs, copyprivate value propagation, thread-local private writes, loop-wrapper conversion to `omp.wsloop`, `nowait` placement, and the warning/serialization path for unstructured workshare CFG.
