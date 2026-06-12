# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/AffineDemotion.cpp

## Purpose
`AffineDemotion.cpp` implements a prototype pass that demotes selected affine dialect operations back to FIR after affine optimizations. The file comment explicitly says it is not part of the production pipeline and needs more work for production use.

## Important APIs/Data Structures
The pass is `AffineDialectDemotion`, exposed as `fir::createAffineDemotionPass`. Rewrite patterns include `AffineLoadConversion`, `AffineStoreConversion`, `ConvertConversion`, and `StdAllocConversion`. Helpers include `affine::expandAffineMap` and `convertMemRef`, which maps an MLIR `MemRefType` shape and element type to a FIR `SequenceType`.

## Control Flow
`runOnOperation` runs on a function, registers rewrite patterns, and applies a partial conversion. `affine.load` becomes `fir.coordinate_of` plus `fir.load`; `affine.store` becomes `fir.coordinate_of` plus `fir.store`; `fir.convert` producing a memref is either replaced by its source or rewritten to a flattened unknown-extent FIR array reference; and `memref.alloc` is rewritten to `fir.alloca`. The conversion target marks `memref.alloc` and memref-producing `fir.convert` illegal, while FIR, SCF, arith, and func dialects are legal.

## Dependencies
The file depends on FIR ops/types, MLIR affine ops and affine utils, memref, SCF, func, dialect conversion, and LLVM debug support. It assumes affine indexing can be expanded into explicit index values before reconstructing FIR coordinate operations.

## Integration Points
This pass is intended to pair with `AffinePromotion.cpp`: promotion creates affine loops and memory operations, then affine optimizations may run, and demotion converts the remaining affine memory surface back into FIR. It is registered through generated pass definitions in `Passes.h.inc` and linked into `FIRTransforms`.

## Risks
The implementation is intentionally incomplete. Demoting memref conversions can lose fixed array extent information by flattening to unknown extent. `AffineLoadConversion` and `AffineStoreConversion` only cover affine load/store, not affine loops or affine ifs. `StdAllocConversion` maps stack-like memref allocation to `fir.alloca`, which may not match all allocation semantics. Partial conversion failure emits a generic diagnostic and fails the pass.

## Test/Build Signals
Tests should exercise affine load/store maps with nontrivial affine expansion, memref-producing `fir.convert`, `memref.alloc`, and failure paths for unsupported affine constructs. Build signals come from the affine, memref, func, SCF, FIR dialect, and affine-utils dependencies in the `FIRTransforms` library.
