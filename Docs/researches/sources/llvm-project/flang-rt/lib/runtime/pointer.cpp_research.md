# Research: sources/llvm-project/flang-rt/lib/runtime/pointer.cpp

## Purpose
`pointer.cpp` implements runtime support for Fortran pointer initialization, association, remapping, allocation, source allocation, deallocation, polymorphic state restoration, and association inquiry.

## Important APIs/Data Structures
Exported APIs include `PointerNullifyIntrinsic`, `PointerNullifyCharacter`, `PointerNullifyDerived`, `PointerSetBounds`, `PointerSetDerivedLength`, `PointerApplyMold`, `PointerAssociateScalar`, `PointerAssociate`, `PointerAssociateLowerBounds`, `PointerAssociateRemapping`, `PointerAssociateRemappingMonomorphic`, `PointerAllocate`, `PointerAllocateSource`, `PointerDeallocate`, `PointerDeallocatePolymorphic`, `PointerIsAssociated`, and `PointerIsAssociatedWith`. Helpers include `PointerRemapping`, `AllocateValidatedPointerPayload`, `GetByteSize`, and `ValidatePointerPayload`.

## Control Flow
Nullification establishes pointer descriptors with type, kind, rank, and pointer attribute. Association copies target descriptors or base addresses and adjusts bounds when requested. Remapping applies a target mold, sets new bounds/strides from a bounds descriptor, and checks element count. Allocation computes payload size, adds a validation footer for the default allocator, allocates, sets strides, and initializes derived types. Deallocation validates pointer descriptors, optional footer integrity, and destroys/finalizes payloads.

## Dependencies
The file depends on pointer declarations, allocator registry, assignment implementation, derived-type initialization/finalization, environment flags, status handling, terminator/tools, and type-info support.

## Integration Points
Compiler-generated pointer operations lower to these runtime symbols. Allocation integrates with the allocator registry and derived-type runtime; deallocation consults `executionEnvironment.checkPointerDeallocation`; source allocation uses assignment semantics.

## Risks
Descriptor rank/type/addendum correctness is critical. Remapping stride math can create invalid views if bounds are wrong. Footer validation only applies to the default allocator. Polymorphic deallocation must restore derived type metadata after payload destruction.

## Test/Build Signals
Tests should cover nullification for intrinsic/character/derived pointers, association with lower bounds, remapping bounds, allocation with derived initialization, `SOURCE=` assignment, invalid descriptor/stat paths, bad pointer deallocation detection, polymorphic deallocation, and `ASSOCIATED` edge cases with zero-sized targets.
