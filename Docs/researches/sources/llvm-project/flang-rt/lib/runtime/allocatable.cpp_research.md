# Research: sources/llvm-project/flang-rt/lib/runtime/allocatable.cpp

## Purpose

`allocatable.cpp` implements public runtime entry points for Fortran allocatable descriptor initialization, allocation, SOURCE= allocation, deallocation, bounds, length parameters, mold application, and `MOVE_ALLOC`.

## Important APIs/Data Structures

Key entries include `AllocatableInitIntrinsic`, `AllocatableInitCharacter`, `AllocatableInitDerived`, `...ForAllocate` variants, `MoveAlloc`, `AllocatableSetBounds`, `AllocatableSetDerivedLength`, `AllocatableApplyMold`, `AllocatableAllocate`, `AllocatableAllocateSource`, `AllocatableDeallocate`, `AllocatableDeallocatePolymorphic`, and `AllocatableDeallocateNoFinal`.

## Control Flow

Initialization establishes descriptors by type. Allocation validates allocatable/unallocated state, allocates payload, and initializes derived objects when needed. SOURCE= allocation validates rank/extent before assignment. Deallocation destroys/finalizes payloads. `MoveAlloc` destroys the destination, transfers descriptor state, nulls the source, and preserves/resets dynamic type metadata.

## Dependencies

It depends on public allocatable APIs, assignment implementation, derived runtime, descriptors, stat/terminator support, type-info, CFI wrappers, and assignment APIs.

## Integration Points

Compiler-lowered ALLOCATE/DEALLOCATE/MOVE_ALLOC operations and CUDA wrappers call these entries to implement standard allocatable semantics.

## Risks

Dynamic type and LEN parameter metadata must survive moves and polymorphic deallocation correctly. SOURCE= rank/extent mismatch handling differs depending on STAT presence. Derived initialization can fail after allocation and must propagate status.

## Test/Build Signals

Build signals are exported allocatable runtime symbols. Tests should cover intrinsic/character/derived initialization, bounds before allocation, SOURCE= extent checks, derived initialization/finalization, polymorphic deallocation reset, MOVE_ALLOC same-object error, and STAT/ERRMSG behavior.
