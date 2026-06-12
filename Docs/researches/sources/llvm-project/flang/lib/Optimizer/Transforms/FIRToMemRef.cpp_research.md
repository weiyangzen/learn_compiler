# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/FIRToMemRef.cpp

## Purpose
`FIRToMemRef.cpp` lowers selected FIR memory operations to the MLIR MemRef dialect while allowing FIR and MemRef values to coexist. It rewrites `fir.alloca`, `fir.load`, `fir.store`, and logical operations around logical memory, inserting boundary `fir.convert` or `fir.bitcast` operations so non-memory FIR users can continue to see FIR-typed values.

## Important APIs/Data Structures
- `FIRToMemRef` is the generated function pass.
- `FIRToMemRefTypeConverter` supplies memref and scalar type conversions.
- `MemRefInfo` is a `FailureOr<pair<Value, SmallVector<Value>>>` containing a converted memref and its indices.
- `SliceInfo` tracks shape, shift, slice triples, projected slices, and projected complex component selectors.
- `eraseOps` collects FIR ops that become dead after load/store lowering.
- `domInfo` supports reuse and placement of conversions.

## Control Flow
The pass first rewrites compatible `fir.alloca` to `memref.alloca`, preserves selected attributes, and replaces the FIR alloca with a conversion back to the original FIR type. It then walks operations and lowers `fir.load`/`fir.store` by calling `getMemRefInfo`, which recognizes array coordinates, coordinate ops, declares, converts, box addresses, block arguments, and device-data producers. Array coordinate lowering computes zero-based memref indices from FIR indices, shape shifts, slices, and descriptor metadata; descriptor-backed or dynamic-layout cases produce `memref.reinterpret_cast` with runtime sizes and strides. Loads/stores are replaced with `memref.load`/`memref.store`, with TBAA copied and value bitcasts/conversions inserted when source and converted element types differ. Logical operations are rewritten to converted logical storage types to avoid extra casts around memory ops.

## Dependencies
The transform depends on FIR/CUF/ACC/OpenMP ops and attributes, FIR type support, `FIRToMemRefTypeConverter`, MLIR memref/arith/func/scf dialects, dominance analysis, verifier hooks, and CUDA/OpenACC device-data attributes.

## Integration Points
This pass is an incremental memory lowering: it does not erase all FIR references, but creates memref views at memory-use sites and converts back for remaining FIR users. It cooperates with descriptor-producing FIR ops such as `fir.embox`, `fir.rebox`, `fir.box_addr`, `fir.array_coor`, and `fir.coordinate_of`, and it preserves CUDA/OpenACC data attributes where possible.

## Risks
Index and layout handling is the main risk. The code has distinct paths for `fir.embox` and `fir.rebox` lower bounds because rebox descriptors may already have adjusted base addresses. Projected slices only lower safely for constant real/imaginary complex component selectors; other projections bail out. Descriptor-owned layout must use runtime box dimensions or strides can be wrong for sliced arrays. Optional arguments require careful insertion around presence checks. The pass allocates `DominanceInfo` manually and must delete it.

## Test/Build Signals
Tests should cover scalar loads/stores, alloca conversion and attribute preservation, static and dynamic array indexing, shape/shift lower bounds, slices, rebox versus embox descriptors, optional argument presence regions, complex real/imag projections, logical arrays, TBAA copying, device-data attributes, and block-argument bases. Verifier checks after produced `memref.load`, `memref.store`, and `memref.reinterpret_cast` are important build signals.
