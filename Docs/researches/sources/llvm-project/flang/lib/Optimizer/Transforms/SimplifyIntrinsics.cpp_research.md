# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/SimplifyIntrinsics.cpp

## Purpose

This file implements a module pass that specializes selected Fortran intrinsic runtime calls into simpler generated helper functions. The generated functions usually contain direct FIR loop nests over boxed arrays, making later inlining and scalar optimization more effective than calling the fully generic runtime entry point.

## Important APIs and data structures

The pass class is `SimplifyIntrinsicsPass`, derived from `fir::impl::SimplifyIntrinsicsBase`.

Important pass methods include `getOrCreateFunction`, `simplifyIntOrFloatReduction`, `simplifyLogicalDim0Reduction`, `simplifyLogicalDim1Reduction`, `simplifyMinMaxlocReduction`, and `simplifyReductionBody`.

Major helper functions include `getSimplificationBuilder`, `genNoneBoxType`, `findDef`, `isOperandAbsent`, `isTrueOrNotConstant`, `isZero`, `findBoxDef`, `findMaskDef`, `getDimCount`, `getArgElementType`, `genReductionLoop`, `genRuntimeSumBody`, `genRuntimeMaxvalBody`, `genRuntimeCountBody`, `genRuntimeAnyBody`, `genRuntimeAllBody`, `genRuntimeMinMaxlocBody`, `genRuntimeDotType`, and `genRuntimeDotBody`.

The file also exports `fir::genMinMaxlocReductionLoop`, a reusable loop generator for minloc/maxloc-style reductions.

## Control flow

`runOnOperation` walks module operations and handles `fir::CallOp` with symbol callees. CUDA device-context calls are skipped. Runtime function names are matched against SUM, DOT_PRODUCT, MAXVAL, COUNT, ANY, ALL, MINLOC, and MAXLOC families.

For SUM and MAXVAL, `simplifyIntOrFloatReduction` requires absent dim and mask, a known positive rank, integer or floating result type, and a recoverable boxed element type. It then creates or reuses a linkonce ODR helper named by callee, rank, and fast-math flags.

COUNT, ANY, and ALL use logical-specific paths that convert FIR logical elements to integer types and generate loop bodies with short-circuiting for ANY and ALL through `fir::IterWhileOp`.

DOT_PRODUCT validates integer or floating result and argument element types, generates a typed helper accepting two opaque boxes, loops over the first argument extent, multiplies elements after conversion to result type, and replaces the runtime call.

MINLOC/MAXLOC have more complex filtering. They reject `back=true`, uncertain masks, character input, unknown ranks, and most DIM forms except rank-one DIM cases. The generated body allocates the result array, initializes indices to zero, applies optional mask handling, tracks first-match state, and stores one-based Fortran indices.

`getOrCreateFunction` creates a helper function only once, gives it `llvm.linkage = linkonce_odr`, calls the supplied body generator, then restores the original insertion point.

## Dependencies

The file depends on FIR builder helpers, HLFIR element type queries, CUF CUDA context checks, runtime entry names, FIR/HLFIR dialects, MLIR LLVM dialect attributes, arith operations, region utilities, and Flang kind mapping. It requires LLVM dialect registration because it creates LLVM linkage attributes.

## Integration points

The pass runs after calls to intrinsic runtime functions have been lowered to FIR calls, but before inlining and codegen. Its generated helpers are module-level `func.func` operations designed to be optimized by subsequent passes. Fast-math flags from the original operation are propagated through a customized `FirOpBuilder` and included in helper names when relevant.

## Risks

Recognition is shape-sensitive. The pass expects argument boxes to be recoverable through `fir.convert` chains and `fir.embox` or `fir.rebox`; otherwise it leaves calls unchanged. Assumed-shape arrays often report rank zero through this analysis and are skipped.

Generated helper names encode some but not all behavior. The file warns that signature or behavior changes may need versioning to avoid static-link compatibility problems. MINLOC/MAXLOC mask and DIM support is partial, and memory allocated for result arrays must match runtime expectations. Floating-point maxima/minima are carefully implemented to avoid problematic LLVM maxnum/minnum behavior, so changes here are correctness-sensitive.

## Test and build signals

Tests should cover SUM, MAXVAL, DOT_PRODUCT, COUNT, ANY, ALL, MINLOC, and MAXLOC replacements; rank-dependent helper names; fast-math name mangling; unsupported forms that remain runtime calls; logical kind handling; mask variants; and generated helper linkage. Build signals include LLVM dialect registration, runtime entry-name macros, and FIR/HLFIR dialect availability.
