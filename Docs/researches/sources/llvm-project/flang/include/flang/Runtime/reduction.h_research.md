# Research: sources/llvm-project/flang/include/flang/Runtime/reduction.h

## Purpose
Declares runtime APIs for standard reduction transformational intrinsics such as `SUM`, `PRODUCT`, bit reductions, location reductions, extrema, `NORM2`, logical reductions, `COUNT`, `PARITY`, and `DOT_PRODUCT`.

## Important APIs/Data Structures
- Scalar typed reductions for no `DIM` or rank-1 cases, with optional `dim` validation and `mask`.
- Descriptor-result `Dim` APIs such as `SumDim`, `ProductDim`, `MaxvalDim`, `MinvalDim`, `Norm2Dim`, `AllDim`, `AnyDim`, `CountDim`, and `ParityDim`.
- Location APIs: `Findloc`, `FindlocDim`, `Maxloc*`, `MaxlocDim`, `Minloc*`, and `MinlocDim`.
- Dot product APIs for integer, unsigned, real, complex hidden-result wrappers, and logical.

## Control Flow
Lowering selects scalar typed entry points when the result is scalar, otherwise passes a result descriptor to a `Dim` API. Runtime validates descriptor element type, applies masks/back flags/kind parameters, allocates descriptor results where required, and computes reductions over array descriptors.

## Dependencies
Includes float128/uint128 support, `cpp-type.h`, `entry-names.h`, `<cfloat>`, `<cinttypes>`, `<complex>`, and `<cstdint>`.

## Integration Points
Used by lowering for a broad set of intrinsic reductions. Complex-valued reductions use C++ wrapper entry points here to avoid exposing C `_Complex` types in C++ code. Location reductions integrate with character, integer, unsigned, and real comparison behavior.

## Risks
The API surface is large and kind-gated; declaration/implementation mismatches are easy. Masked empty reductions, `BACK=`, `KIND=`, dimension validation, character extrema, complex hidden results, and 128-bit/extended-real gating are high-risk areas.

## Test/Build Signals
Tests should cover every intrinsic family with and without `DIM`, masks, empty arrays, all supported kind categories, `BACK=` for location intrinsics, `KIND=` result arrays, dot product shape errors, complex values, and extended kind build configurations.
