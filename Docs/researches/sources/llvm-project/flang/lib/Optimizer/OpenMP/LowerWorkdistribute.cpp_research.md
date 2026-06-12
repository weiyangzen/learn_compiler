# Research: sources/llvm-project/flang/lib/Optimizer/OpenMP/LowerWorkdistribute.cpp

## Purpose
This pass lowers and optimizes `omp.workdistribute` regions produced for Fortran array-style work distribution. It identifies unordered FIR loops and selected Fortran runtime assignments inside `target { teams { workdistribute } }`, rewrites them into concrete OpenMP parallel/distribute/wsloop/loop_nest forms, hoists non-kernel work to the host side, and replaces target heap allocation/free and array assignment calls with OpenMP target-runtime operations.

## Important APIs and Data Structures
- `LowerWorkdistributePass` derives from generated `LowerWorkdistributeBase`.
- Validation and selection helpers include `verifyTargetTeamsWorkdistribute`, `shouldParallelize`, `isRuntimeCall`, and `getPerfectlyNested`.
- Work-distribution rewrites include `fissionWorkdistribute`, `workdistributeRuntimeCallLower`, `workdistributeDoLower`, and `teamsWorkdistributeToSingleOp`.
- Target-region restructuring uses `splitTargetData`, `getNestedOpToIsolate`, `isolateOp`, `fissionTarget`, and `SplitResult`.
- Host/device data repair uses `TempOmpVar`, `allocateTempOmpVar`, `computeAllocsCacheRecomputable`, `createBlockArgsAndMap`, `reloadCacheAndRecompute`, and `HostEvalVars`.
- Runtime replacement helpers generate `omp_get_mapped_ptr`, `omp_target_memcpy`, `omp.target_allocmem`, and `omp.target_freemem` calls/ops.

## Control Flow
The pass first verifies that each workdistribute is nested in a supported teams shape and contains only supported runtime calls. It then fissions workdistribute regions so each parallelizable operation is isolated, lowers scalar-to-array `_FortranAAssign` runtime calls to unordered FIR loops when possible, lowers unordered FIR do loops to composite `parallel/distribute/wsloop/loop_nest`, and hoists remaining single workdistribute contents out of teams regions.

When a target region is affected, the pass wraps it in `omp.target_data`, creates inner map-info operations, then recursively fissions target regions around isolated teams kernels. Prefix operations are moved to host via `moveToHost`, where target allocations/frees are replaced by OpenMP target allocation/free operations and `_FortranAAssign` is replaced with mapped-pointer lookup plus `omp_target_memcpy`. Values needed across target splits are either recomputed or cached through temporary mapped variables.

## Dependencies
The file depends on FIR builder and dialect operations, HLFIR/OpenMP utility headers, Flang transform/pass declarations, MLIR slice analysis, OpenMP dialect, dialect conversion and greedy rewriting infrastructure, arith/LLVM dialect operations and types, indexing utilities, memory-effect interfaces, and LLVM OpenMP constants.

## Integration Points
This pass sits after FIR has lowered array statements and OpenMP workdistribute constructs, and before final OpenMP target/device lowering. It converts high-level workdistribute structure into standard OpenMP dialect constructs and repairs target data movement so multiple isolated kernels share data through a surrounding target-data region.

## Risks
The implementation is large and pattern-specific. It only supports `_FortranAAssign` among FIR runtime calls, with additional restrictions for scalar-source/array-destination lowering. It assumes single-block teams/workdistribute/target regions in many paths and emits errors for unsupported shapes. Target fission requires correct classification of recomputable versus cached dependencies; mistakes can introduce dominance, stale value, or mapping bugs. Several helper comments expose misspellings and narrow assumptions, such as row-major flat-index conversion and 64-bit `size_t` assumptions.

## Test and Build Signals
The pass builds in `FlangOpenMPTransforms`. Tests should cover validation failures, fission of mixed workdistribute contents, unordered FIR loop lowering, scalar-to-array assignment replacement, target-data splitting, host hoisting of allocation/free/runtime assignment, device versus host-module host-eval handling, multi-kernel target fission, cache/recompute dependencies, and verifier-clean OpenMP/FIR after the pass.
