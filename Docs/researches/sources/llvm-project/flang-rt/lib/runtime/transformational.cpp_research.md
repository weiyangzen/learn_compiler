# Research: sources/llvm-project/flang-rt/lib/runtime/transformational.cpp

## Purpose

`transformational.cpp` implements descriptor-oriented transformational intrinsics that rearrange or duplicate data: `CSHIFT`, `EOSHIFT`, `PACK`, `RESHAPE`, `SPREAD`, `TRANSPOSE`, `UNPACK`, shallow copy helpers, and array-valued `BESSEL_JN`/`BESSEL_YN` helpers.

## Important APIs/Data Structures

- `ShiftControl` validates and reads scalar or rank-`ARRAY.rank()-1` shift descriptors for `CSHIFT` and `EOSHIFT`.
- `DefaultInitialize` fills `EOSHIFT` results with default boundary values.
- `AllocateResult` establishes and allocates result descriptors while preserving source type addendum metadata.
- `AllocateBesselResult`, `DoBesselJn`, `DoBesselYn`, and `X0` variants implement array-valued Bessel recurrence helpers.
- Public entry points include `BesselJn*`, `BesselYn*`, `Cshift`, `CshiftVector`, `Eoshift`, `EoshiftVector`, `Pack`, `Reshape`, `ShallowCopy`, `ShallowCopyDirect`, `Spread`, `Transpose`, and `Unpack`.

## Control Flow

Result-producing intrinsics validate ranks, element sizes, type codes, and conformability, allocate a descriptor with one-based bounds, and then copy elements with descriptor subscripts.

`CSHIFT` computes a per-section cyclic shift, maps result subscripts to source subscripts with wraparound along `DIM`, and copies elements. The vector variant handles rank-one arrays with a scalar shift.

`EOSHIFT` is similar but does not wrap; out-of-range source positions are filled from `BOUNDARY=` or by default initialization. It validates boundary rank, type, element length, shape, and derived type compatibility.

`PACK` counts true mask entries, sizes the result from `VECTOR=` or true count, copies selected source elements, then fills remaining result elements from `VECTOR=`. `UNPACK` performs the inverse, consuming vector elements for true mask entries and field elements otherwise.

`RESHAPE` validates `SHAPE=`, optional `PAD=`, and optional `ORDER=`, allocates the target shape, then fills result order from source and cyclic pad elements. `SPREAD` inserts a dimension and repeats source elements. `TRANSPOSE` swaps two matrix dimensions.

## Dependencies

- `copy.h` supplies `CopyElement`.
- Runtime `Descriptor`, `Terminator`, `tools`, and `type-info` APIs provide descriptor validation, allocation, shallow copying, derived-type checks, and integer extraction.
- `flang/Common/float128.h` and feature macros gate extended Bessel entry points.
- Shared helper functions such as `CheckConformability`, `ShallowCopy`, `GetInt64Safe`, and `IsLogicalElementTrue` are central to this file.

## Integration Points

- Lowered transformational intrinsics call these runtime APIs when compile-time lowering cannot inline the operation.
- The file preserves descriptor addenda for derived/polymorphic results, integrating with runtime type metadata.
- `ShallowCopy` and `ShallowCopyDirect` expose the shared bytewise descriptor copy utility as runtime entry points.
- Bessel helpers integrate scalar libm-computed endpoint values from lowering with runtime array allocation and recurrence filling.

## Risks

- Many operations are shallow element copies; derived-type components with allocatable or pointer semantics are not finalized or deep-copied here.
- `RESHAPE` multiplies extents into `std::size_t` without explicit overflow checks.
- `SPREAD` loops with `n -= ncopies`; if `ncopies` is zero and the result has zero elements this is harmless, but any future shape logic that produces elements with zero copies would hang.
- `CSHIFT` and `EOSHIFT` depend on correct lower-bound handling when mapping result subscripts to source or shift descriptors.
- Boundary derived-type checks compare runtime type pointers; separately instantiated equivalent type descriptors would not be treated as equal.

## Test/Build Signals

- Tests should cover all intrinsics with non-default lower bounds, zero extents, masks, boundary/vector/pad/order arguments, and derived-type descriptors.
- `RESHAPE` tests should include bad `SHAPE=`, insufficient source without pad, invalid `ORDER=`, and cyclic pad behavior.
- `CSHIFT`/`EOSHIFT` need scalar and array shift tests, positive and negative shifts, and per-section shifts.
- Bessel tests should cover `n2 < n1`, `x == 0`, supported real kinds, and conditional extended-kind builds.
