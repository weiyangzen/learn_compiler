# Research: sources/llvm-project/flang/lib/Optimizer/HLFIR/Transforms/SimplifyHLFIRIntrinsics.cpp

## Purpose

This file implements the `simplify-hlfir-intrinsics` pass. The pass rewrites selected HLFIR transformational and character intrinsics from runtime-call-oriented operations into inline HLFIR/FIR/arith IR when the inline form is expected to be profitable or enables later optimization.

Covered intrinsics include transpose, reductions (`sum`, `product`, `all`, `any`, `count`, `maxval`, `minval`, `maxloc`, `minloc`), array shifts (`cshift`, `eoshift`), character comparison and `index`, matrix operations (`matmul`, `matmul_transpose`, `dot_product`), and `reshape`. The file also defines the `flang-inline-matmul-as-elemental` command-line switch.

## Important APIs/Data Structures

- `ProductFactory` builds accumulation expressions for numeric, complex, integer, and logical products. It handles complex conjugation for `dot_product` and converts mixed real/complex operands into the result product type.
- `TransposeAsElementalConversion` rewrites `hlfir.transpose` into `hlfir.elemental` by swapping two-dimensional indices.
- `ReductionAsElementalConverter` is the common framework for total and partial reductions. Derived classes provide source, `dim`, optional `mask`, initial values, per-element reduction logic, final result shaping, and ordering policy.
- `MinMaxlocAsElementalConverter`, `MinMaxvalAsElementalConverter`, `SumAsElementalConverter`, `ProductAsElementalConverter`, `AllAnyAsElementalConverter`, and `CountAsElementalConverter` implement specific reduction semantics.
- `ArrayShiftConversion<hlfir::CShiftOp|hlfir::EOShiftOp>` lowers shifts either to `hlfir.elemental` or to `hlfir.eval_in_mem` with explicit copy/init loops when the leading dimension can benefit from in-memory handling.
- `CmpCharOpConversion` and `IndexOpConversion` inline selected character operations using loop reductions.
- `MatmulConversion`, `DotProductConversion`, and `ReshapeAsElementalConversion` provide specialized inline forms for array transformational intrinsics.
- `SimplifyHLFIRIntrinsics::runOnOperation` registers all rewrite patterns and runs `applyPatternsGreedily` with region simplification disabled.

## Control Flow

The pass builds a `RewritePatternSet` and applies it greedily over the current operation. Most patterns follow the same flow: validate that the case is safe and profitable, generate HLFIR/FIR IR through `fir::FirOpBuilder`, replace the original HLFIR intrinsic op, or return a match failure so later lowering can keep the runtime path.

Reduction conversion first determines whether the reduction is total or partial. Total reductions generate loop nests directly with `hlfir::genLoopNestWithReductions`; partial reductions build the result shape by removing the `DIM` extent and wrap the reduction loop inside `hlfir.elemental`. Optional masks are handled by presence checks and conditional reduction updates.

Array shift conversion validates `DIM`, rejects unsupported type cases, and chooses between an elemental mapping and an `eval_in_mem` implementation. The in-memory path emits explicit copy loops for shifted source segments and, for `eoshift`, initialization loops for boundary values.

`matmul_transpose` is always eligible for elemental expansion. Plain `matmul` is only registered when `forceMatmulAsElemental` is true or the pass option permits new side effects, because the default in-memory lowering introduces `hlfir.eval_in_mem` side effects that can interfere with CSE and optimized bufferization.

## Dependencies

The file depends heavily on FIR and HLFIR builders and utilities: `FIRBuilder`, `HLFIRTools`, `IntrinsicCall`, `Character`, `Complex`, FIR/HLFIR dialect operations, and HLFIR pass declarations. It also uses MLIR arith operations, locations, pass infrastructure, and the greedy rewrite driver.

## Integration Points

This pass sits before later HLFIR/FIR lowering and optimization. By turning intrinsics into `hlfir.elemental`, `hlfir.eval_in_mem`, explicit FIR loops, and scalar arithmetic, it exposes optimization opportunities such as loop fusion, CSE, bufferization improvements, and vectorization.

It also integrates with compiler policy knobs: fast-math flags control whether floating reductions can be unordered, `fpMaxminBehavior` controls min/max semantics, `allowNewSideEffects` controls plain `matmul` expansion, and `flang-inline-matmul-as-elemental` overrides the default matmul strategy.

## Risks

The largest correctness risks are Fortran semantic edge cases: NaN handling in min/max reductions, `BACK` and `DIM` behavior for location reductions, optional masks and `eoshift` boundaries, character kind/length rules, polymorphic entities, and derived types with non-trivial assignment/finalization. The file intentionally rejects several unsupported cases with match failures or `TODO`.

Performance risk is also explicit. Some inline forms increase code size or are slower than runtime calls; for example `index` avoids inlining forward kind-1 searches, and `matmul` has a guarded in-memory path. Incorrect unordered reduction marking could change floating-point results unless fast-math and min/max behavior are respected.

## Test/Build Signals

Build coverage requires the HLFIR pass tablegen include and all referenced FIR/HLFIR builder APIs to compile. Behavioral signals should come from HLFIR optimization tests that check rewritten IR for each supported intrinsic and negative tests that confirm unsupported cases remain as runtime-lowered HLFIR ops. Important test axes include total versus partial reductions, scalar and array masks, optional arguments, NaN-sensitive min/max, `cshift`/`eoshift` DIM variants, character length corner cases, and `matmul` option combinations.
