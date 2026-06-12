# Research: sources/llvm-project/flang-rt/lib/runtime/support.cpp

## Purpose

`support.cpp` provides small descriptor support APIs used by lowered Fortran code and runtime clients. The functions expose contiguity and assumed-size queries and provide a descriptor-copy helper that can update dynamic type, attribute, element length, and lower bounds.

## Important APIs/Data Structures

- `RTDEF(IsContiguous)(const Descriptor &)` returns full descriptor contiguity.
- `RTDEF(IsContiguousUpTo)(const Descriptor &, int dim)` returns contiguity up to a dimension.
- `RTDEF(IsAssumedSize)(const Descriptor &)` delegates to ISO C descriptor assumed-size detection.
- `RTDEF(CopyAndUpdateDescriptor)` copies one descriptor and optionally changes dynamic derived type, CFI attribute, and lower bounds.
- `LowerBoundModifier` selects preserved, one-based, or zero-based lower bounds.

## Control Flow

The query APIs are direct wrappers around `Descriptor` and ISO helper methods.

`CopyAndUpdateDescriptor` starts with `to = from`. If a new dynamic derived type is supplied, it requires an addendum, stores the derived-type pointer there, and updates `elem_len` to the type size. It then overwrites the descriptor attribute and optionally rewrites every dimension lower bound to either one or zero.

## Dependencies

- `flang/Runtime/support.h` declares the public runtime APIs and `LowerBoundModifier`.
- `ISO_Fortran_util.h` supplies `ISO::IsAssumedSize`.
- `flang-rt/runtime/descriptor.h` supplies `Descriptor`, `DescriptorAddendum`, and dimension manipulation.
- `flang-rt/runtime/type-info.h` supplies `typeInfo::DerivedType`.

## Integration Points

- Lowering can call these APIs for descriptor inquiry intrinsics or descriptor adaptation around polymorphic and pointer/allocatable operations.
- `CopyAndUpdateDescriptor` is a bridge between compile-time descriptor manipulation and runtime dynamic type metadata.
- Attribute updates use ISO C descriptor attribute constants, so this file sits at the Fortran runtime/ISO descriptor boundary.

## Risks

- Supplying `newDynamicType` for a descriptor without an addendum triggers an internal check.
- Updating `elem_len` from a derived type assumes the descriptor's storage and addendum semantics match that dynamic type.
- Lower-bound rewriting preserves extents but changes indexing semantics; callers must request it deliberately.
- The file performs shallow descriptor copies only; it does not allocate or copy array data.

## Test/Build Signals

- Tests should verify full and prefix contiguity, assumed-size descriptors, attribute changes, dynamic type replacement, and lower-bound modes.
- Descriptor-copy tests should include ranked arrays and scalar descriptors.
- Polymorphic tests should ensure derived-type addendum updates are visible through later descriptor use.
