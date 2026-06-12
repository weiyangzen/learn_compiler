# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/AffinePromotion.cpp

## Purpose
`AffinePromotion.cpp` implements a prototype FIR-to-affine promotion pass. It recognizes restricted `fir.do_loop`, `fir.if`, and FIR array access patterns and rewrites them to affine dialect operations for experimentation with affine optimizations.

## Important APIs/Data Structures
The pass is `AffineDialectPromotion`, exposed by `fir::createPromoteToAffinePass`. Analysis state is held by `AffineFunctionAnalysis`, `AffineLoopAnalysis`, `AffineIfAnalysis`, and `AffineIfCondition`. Rewrite patterns are `AffineLoopConversion` and `AffineIfConversion`. Index helpers include `createArrayIndexAffineMap`, `constantIntegerLike`, `coordinateArrayElement`, `populateIndexArgs`, `createAffineOps`, `rewriteLoad`, `rewriteStore`, and `rewriteMemoryOps`.

## Control Flow
The pass builds an `AffineFunctionAnalysis` for the function, then uses `walkAndApplyPatterns`. Loop analysis permits promotion only when final values are unused, nested loops are promotable, nested ifs are analyzed, and memory operations use `fir.array_coor` with loop induction-variable coordinates and not `fir.box`. Loop conversion creates `affine.for`, splices the FIR loop body, rewrites region iter args and induction variables, converts `fir.load`/`fir.store` through affine apply/load/store, and erases the original loop. If conversion builds an `IntegerSet` from supported integer comparisons and moves then/else bodies into `affine.if`.

## Dependencies
The file depends on FIR ops/types, MLIR affine, arith, func, SCF, integer set APIs, walk-pattern rewrite driver, DenseMap, and LLVM debug logging. It assumes simple affine-expressible integer expressions using add, subtract, multiply, unsigned remainder, constants, and block arguments.

## Integration Points
This pass is a front half for affine experimentation and is meant to be paired with `AffineDemotion.cpp`. It integrates with FIR array lowering by translating `fir.array_coor` plus shape/shape_shift/slice metadata into affine maps and memref conversions.

## Risks
The file explicitly states it is not production-ready. It rejects `fir.box` memory references, `fir.coordinate_of`, loops with used final values, `fir.if` with results, and conditions that cannot become integer sets. Generic loop bounds rely on affine formulas for step handling and are sensitive to nonpositive or dynamic steps. Array indexing support depends on recognizable shape operations; unsupported shapes can lead to missing index arguments or emitted errors.

## Test/Build Signals
Tests should cover positive constant steps, generic dynamic steps, nested promotable loops, rejected final-value loops, supported and unsupported `fir.if` predicates, shape/shape_shift/slice indexing, and load/store rewriting. Build coverage requires affine, func, SCF, FIR, and walk-pattern rewrite support in `FIRTransforms`.
