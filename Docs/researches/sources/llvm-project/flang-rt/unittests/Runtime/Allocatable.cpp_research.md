# Research: sources/llvm-project/flang-rt/unittests/Runtime/Allocatable.cpp

## Purpose
Tests core allocatable runtime APIs: `MOVE_ALLOC`, allocation from scalar or zero-size `SOURCE=`, and preserving allocated descriptors during type initialization.

## Important APIs/data structures
Uses `Descriptor::Create`, `TypeCode`, `CFI_attribute_allocatable`, `RTNAME(MoveAlloc)`, `RTNAME(AllocatableSetBounds)`, `RTNAME(AllocatableAllocateSource)`, `RTNAME(AllocatableAllocate)`, and `RTNAME(AllocatableInitIntrinsicForAllocate)`.

## Control flow
Tests construct allocatable descriptors, set bounds, allocate storage, move allocation ownership between descriptors with different `stat` and `errmsg` argument combinations, allocate from scalar and zero-size sources, and check that initializing an already allocated unlimited-polymorphic descriptor does not reset allocation state.

## Dependencies
Includes public allocatable API, GoogleTest, and runtime descriptor tools.

## Integration points
Included in `RuntimeTests`; directly validates entry points used by lowered `ALLOCATE`, `DEALLOCATE`, and `MOVE_ALLOC` semantics.

## Risks
The tests rely on exact status value `109` and error message text for same-address `MOVE_ALLOC`. Descriptor lower-bound behavior for zero-size source allocation is a subtle compatibility area.

## Test/build signals
Passes when allocation state, descriptor extents, copied scalar values, and error reporting match expected runtime semantics.
