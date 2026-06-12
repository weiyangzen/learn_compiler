# Research: sources/llvm-project/flang/lib/Optimizer/Builder/Runtime/Transformational.cpp

## Purpose

`Transformational.cpp` emits runtime calls for transformational Fortran intrinsics that produce arrays or descriptor-backed results. It covers Bessel sequence generation, shifts, matmul variants, pack/reshape/spread/transpose/unpack, and shallow copy helpers.

## Important APIs and Data Structures

- Bessel APIs: `genBesselJn`, `genBesselJnX0`, `genBesselYn`, and `genBesselYnX0`, with forced real*10 and real*16 signatures.
- Array transformation APIs: `genCshift`, `genCshiftVector`, `genEoshift`, `genEoshiftVector`, `genMatmul`, `genMatmulTranspose`, `genPack`, `genReshape`, `genShallowCopy`, `genSpread`, `genTranspose`, and `genUnpack`.
- `ForcedMatmulTypeModel` and macro-generated `ForcedMatmul*`/`ForcedMatmulTranspose*` structs use `matmul-instances.inc` to provide type-specific runtime declarations.
- Data is mostly FIR descriptors or descriptor references for result, source, shape, mask, vector, and matrix boxes.

## Control Flow

Bessel helpers dispatch on the scalar `x` type and select the corresponding runtime function; the `X0` variants use a reduced signature for zero input. Shift, pack, reshape, shallow copy, spread, transpose, and unpack helpers directly resolve the named runtime function, add source-file/source-line diagnostics, build arguments, and emit a call.

`genMatmul` and `genMatmulTranspose` unwrap element types from both matrix descriptors, derive Fortran category/kind, expand `matmul-instances.inc` macros to choose the matching runtime symbol, and emit a descriptor-result runtime call. `genMatmul` treats unsigned/integer combinations as integer-compatible when both operands are integer-like; transpose dispatch requires exact category/kind matches.

## Dependencies

The file depends on `Transformational.h`, box and character helpers, `FIRBuilder.h`, `RTBuilder.h`, optimizer support utilities, runtime headers `matmul-transpose.h`, `matmul.h`, and `transformational.h`, plus `flang/Runtime/matmul-instances.inc`.

## Integration Points

Intrinsic lowering calls these builders when transformational intrinsics are delegated to the runtime. The generated calls integrate result descriptor allocation/metadata prepared by lowering with runtime implementations that fill the descriptor. Matmul type dispatch must remain aligned with the runtime-generated instance list.

## Risks

Runtime ABI drift is a risk for forced Bessel and macro-generated Matmul signatures. Source-line argument indices differ by runtime function. Matmul dispatch depends on correct descriptor element unwrapping and category/kind mapping; unsigned treatment in `genMatmul` is intentionally broader than transpose and could be sensitive to runtime semantics. Result descriptors must be allocated and shaped correctly by callers before calls that fill them.

## Test and Build Signals

Build signals include successful inclusion and expansion of `matmul-instances.inc` and symbol lookup for all transformational runtime functions. Test signals include IR checks for selected runtime symbols by type, execution tests for Bessel ranges and zero cases, cshift/eoshift scalar and vector shifts, matmul and matmul-transpose across supported categories/kinds, and descriptor-result validation for pack, reshape, shallow copy, spread, transpose, and unpack.
