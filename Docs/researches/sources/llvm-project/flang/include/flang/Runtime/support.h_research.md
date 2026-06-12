# Research: sources/llvm-project/flang/include/flang/Runtime/support.h

## Purpose
Declares general runtime support helpers for descriptor contiguity inquiries, assumed-size detection, and descriptor copying with dynamic type/attribute/lower-bound updates.

## Important APIs/Data Structures
- `LowerBoundModifier` enum: `Preserve`, `SetToOnes`, and `SetToZeroes`.
- `IsContiguous(const Descriptor &)`.
- `IsContiguousUpTo(const Descriptor &, int)`.
- `IsAssumedSize(const Descriptor &)`.
- `CopyAndUpdateDescriptor(Descriptor &to, const Descriptor &from, const typeInfo::DerivedType *newDynamicType, ISO::CFI_attribute_t newAttribute, LowerBoundModifier newLowerBounds)`.

## Control Flow
Inquiry functions inspect descriptor metadata and return predicates. `CopyAndUpdateDescriptor` copies descriptor contents, optionally replaces dynamic type, sets a new CFI attribute, and applies lower-bound policy.

## Dependencies
Includes ISO Fortran binding wrapper, `entry-names.h`, `<cstddef>`, and `<cstdint>`. Forward-declares `Descriptor` and `typeInfo::DerivedType`.

## Integration Points
Used across lowering/runtime support for contiguity checks, descriptor adaptation, pointer/allocatable/argument passing, and handling assumed-size arrays.

## Risks
Contiguity depends on strides, extents, and dimension ordering. Descriptor copying must preserve or update addenda consistently. Lower-bound rewriting affects user-visible inquiry intrinsics and pointer/argument semantics.

## Test/Build Signals
Tests should cover contiguous and strided arrays, zero-size arrays, contiguity up to dimensions, assumed-size descriptors, descriptor copies with dynamic type changes, attribute changes, and each lower-bound modifier.
