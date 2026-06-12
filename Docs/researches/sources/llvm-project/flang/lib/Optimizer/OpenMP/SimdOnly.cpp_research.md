# Research: sources/llvm-project/flang/lib/Optimizer/OpenMP/SimdOnly.cpp

## Purpose

`SimdOnly.cpp` implements the cleanup pass used for `-fopenmp-simd`. After parse-tree rewriting removes most non-SIMD OpenMP semantics, this pass erases or inlines remaining OpenMP operations while preserving real `omp.simd` constructs.

## Important APIs and Data Structures

- `SimdOnlyConversionPattern` is a `RewritePattern` that matches any OpenMP dialect operation.
- `SimdOnlyPass` applies the pattern greedily to a module with region simplification disabled.
- The pattern preserves `omp.simd` internals such as `omp.yield`, `omp.scan`, `omp.loop_nest`, and `omp.terminator`.
- Cleanup cases handle `omp.private`, `omp.declare_reduction`, `omp.map.bounds`, `omp.map.info`, and `omp.threadprivate`.
- `inlineSimpleOp()` removes wrapper operations such as teams, parallel, target, wsloop, and distribute by inlining their regions.

## Control Flow

For each OpenMP op, the pattern first rejects non-OpenMP operations and plain SIMD constructs. Composite `omp.simd` operations are kept but have the composite flag cleared. Symbol-like helper ops are erased only if they are not still used by a SIMD construct. Map info is replaced by its underlying pointer and threadprivate by its symbol address. Wrapper OpenMP ops are inlined; single-block regions are spliced directly, while multi-block regions are connected with `cf.br` before inlining.

## Dependencies

The file depends on FIR builders for branch insertion context, OpenMP dialect ops, MLIR function and control-flow dialects, rewrite infrastructure, greedy pattern application, and LLVM debug support.

## Integration Points

The HLFIR-to-FIR pipeline runs `createSimdOnlyPass()` when OpenMP mode is SIMD-only. It consumes OpenMP IR left by earlier lowering and produces mostly non-OpenMP IR plus preserved SIMD constructs for later code generation.

## Risks

Any unhandled OpenMP operation emits an op error and fails the pass, so parse-tree rewriting and this cleanup must stay aligned as new OpenMP ops are introduced. Inlining multi-block regions requires careful block-argument and terminator cleanup. Erasing private/reduction declarations must not remove symbols still referenced by preserved SIMD operations. Replacing maps and threadprivate ops changes SSA users and must only occur after non-SIMD OpenMP semantics have been discarded.

## Test and Build Signals

Build signals include pass registration and linkage against OpenMP, control-flow, function, and FIR builder libraries. Tests should cover composite SIMD cleanup, preservation of loop nests/yields/scans, erasure of unused private and reduction declarations, target/teams/parallel/wsloop/distribute inlining, multi-block region inlining, map-info replacement, threadprivate replacement, and failure diagnostics for unexpected residual OpenMP ops.
