# Research: sources/llvm-project/flang/include/flang/Runtime/transformational.h

## Purpose
Declares runtime APIs for type-independent transformational intrinsics that allocate/rearrange array data, plus Bessel sequence helpers and shallow-copy operations.

## Important APIs/Data Structures
- Array rearrangement APIs: `Reshape`, `Cshift`, `CshiftVector`, `Eoshift`, `EoshiftVector`, `Pack`, `Spread`, `Transpose`, and `Unpack`.
- Bessel sequence APIs: `BesselJn_*`, `BesselJnX0_*`, `BesselYn_*`, and `BesselYnX0_*` over supported real kinds.
- Copy APIs: `ShallowCopy` and `ShallowCopyDirect`.
- Uses `Descriptor` for all array/result arguments and `CppTypeFor`/`CppFloat128Type` for extended real signatures.

## Control Flow
Lowering passes descriptors for sources, masks, shapes, pads, boundaries, vectors, and results. Most APIs establish/allocate result descriptors. Vector variants handle scalar shift cases. Shallow copy allocates or writes conforming top-level values without recursive derived-type assignment actions.

## Dependencies
Includes float128 support, `cpp-type.h`, `entry-names.h`, and `<cinttypes>`.

## Integration Points
Used by lowering for `RESHAPE`, `CSHIFT`, `EOSHIFT`, `PACK`, `SPREAD`, `TRANSPOSE`, `UNPACK`, Bessel transformational forms, and copy operations where top-level descriptor copying is required. Comments note these are naive allocating implementations, leaving room for optimized lowering/view forms.

## Risks
Shape conformance, optional pad/order/boundary/vector arguments, result allocation, and descriptor element type preservation are high-risk areas. `ShallowCopy` intentionally skips recursive assignment/finalization behavior and must not replace semantic assignment.

## Test/Build Signals
Tests should cover each transformational intrinsic across ranks, masks, empty arrays, vector/scalar shifts, optional arguments, character and derived-type elements, Bessel ranges, shallow copy of allocated/unallocated descriptors, and direct copy conformance failures.
