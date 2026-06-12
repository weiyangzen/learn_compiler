# Research: sources/llvm-project/flang-rt/unittests/Runtime/Pointer.cpp

## Purpose
This file tests pointer allocation, deallocation, mold application, source allocation, zero-size source allocation, polymorphic deallocation, and pointer remapping descriptor safety.

## Important APIs/data structures
The tests use `Descriptor::Create`, `StaticDescriptor`, `MakeArray`, `TypeCode`, descriptor bounds, and `ZeroBasedIndexedElement`. Runtime calls include `PointerSetBounds`, `PointerAllocate`, `PointerDeallocate`, `PointerDeallocatePolymorphic`, `PointerApplyMold`, `PointerAllocateSource`, `PointerAssociateRemapping`, and `PointerIsAssociated`.

## Control flow
Tests create pointer descriptors, set bounds, allocate, verify association and bounds, then deallocate or destroy. Source allocation tests create scalar and zero-size descriptors. The remapping test allocates a three-dimensional target, maps a one-dimensional pointer using a bounds descriptor, and scans unused static descriptor storage for accidental overwrites.

## Dependencies
Dependencies include `flang/Runtime/pointer.h`, runtime descriptor headers, `tools.h`, and gtest.

## Integration points
These tests cover runtime APIs used by lowered Fortran pointer statements and `ALLOCATE` with `MOLD=` or `SOURCE=`. They validate descriptor mutation, polymorphic metadata propagation, allocation state, and remapping bounds.

## Risks
Pointer descriptors are mutable and easy to corrupt. The remapping test explicitly guards against writes past the pointer descriptor. Zero-size allocation has special lower/upper bound behavior and can regress separately from ordinary allocation.

## Test/build signals
Passing tests indicate pointer runtime allocation state and descriptor metadata are maintained correctly. Failures often indicate lifetime, bounds, polymorphic type, or descriptor overwrite bugs.
