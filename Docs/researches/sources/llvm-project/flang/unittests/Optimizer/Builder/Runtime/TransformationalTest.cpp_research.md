# Research: sources/llvm-project/flang/unittests/Optimizer/Builder/Runtime/TransformationalTest.cpp

## Purpose
This GoogleTest validates runtime-call generation for transformational intrinsics such as Bessel sequence generation, shifts, matrix multiplication, packing, reshaping, spreading, transposing, and unpacking.

## Important APIs/Data Structures
- Runtime generators include `genBesselJn`, `genBesselJnX0`, `genBesselYn`, `genBesselYnX0`, `genCshift`, `genCshiftVector`, `genEoshift`, `genEoshiftVector`, `genMatmul`, `genPack`, `genReshape`, `genSpread`, `genTranspose`, and `genUnpack`.
- `RuntimeCallTest` provides common result box, array, integer, and real types.
- Helper routines parameterize Bessel and matmul checks across real kinds.
- `checkCallOpFromResultBox()` verifies call names and arities through result values.

## Control Flow
Each test creates placeholder operands required by the transformational intrinsic, calls the matching runtime generator, and validates the runtime symbol such as `_FortranACshift`, `_FortranAEoshiftVector`, `_FortranAMatmulReal4`, `_FortranAPack`, `_FortranAReshape`, `_FortranASpread`, `_FortranATranspose`, or `_FortranAUnpack`.

## Dependencies
The file includes `Runtime/Transformational.h`, the shared runtime-call base, and GoogleTest. It relies on FIR builder support for undefined values and constants.

## Integration Points
Transformational intrinsics often require descriptor-heavy runtime support. This test protects the lowering layer's selection of runtime entry points and result-passing convention.

## Risks
The tests do not validate array semantics, shape computation, or runtime results. They are sensitive to ABI naming and to whether a generator returns a value directly or writes through a result box.

## Test/Build Signals
Included in `FlangOptimizerTests`. Passing confirms the covered transformational intrinsic builders emit expected runtime calls.
