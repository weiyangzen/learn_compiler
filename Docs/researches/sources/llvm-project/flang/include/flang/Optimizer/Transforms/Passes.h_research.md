# Research: sources/llvm-project/flang/include/flang/Optimizer/Transforms/Passes.h

## Purpose
`Transforms/Passes.h` declares FIR optimizer transform pass constructors, generated pass registration APIs, rewrite-population functions, and transform-specific option types.

## Important APIs/data structures
The file defines `fir::LICMNestedHoistingMode` with `None`, `Cheap`, and `Aggressive`. It includes generated declarations via `Passes.h.inc`. Explicit APIs include constructors for affine demotion/promotion, array value copy, mem data-flow optimization, debug info, algebraic simplification, vscale attributes, plus `populateFIRToSCFRewrites`, `populateCfgConversionRewrites`, and `populateSimplifyFIROperationsPatterns`.

## Control flow
Pipeline builders instantiate passes through generated or explicit constructors. Rewrite-population functions fill `mlir::RewritePatternSet` objects used by conversion or simplification passes. Generated registration macros expose all TableGen-defined transform passes.

## Dependencies
The header depends on CUF dialect, FIR ops, LLVM and OpenMP dialect headers, MLIR pass infrastructure, and generated TableGen artifacts.

## Integration points
`Pipelines.h` includes this header to build FIR optimizer and codegen-preparation pipelines. Transform implementation files include it for pass option structures and registration.

## Risks
Option enum values must stay synchronized with `Passes.td`. Adding passes or pattern APIs may require additional dialect includes to keep generated declarations compilable.

## Test/build signals
Build coverage confirms generated declarations and explicit constructors match implementations. Pass registration tests and rewrite-specific IR tests cover runtime behavior.
