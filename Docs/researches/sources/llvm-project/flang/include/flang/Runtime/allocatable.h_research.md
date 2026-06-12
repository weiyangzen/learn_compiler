# Research: sources/llvm-project/flang/include/flang/Runtime/allocatable.h

## Purpose
Defines the public runtime entry points used by lowering to initialize, allocate, query, move, and deallocate Fortran allocatable variables, dummy arguments, and components. The header documents descriptor state requirements for ALLOCATE, DEALLOCATE, MOLD=, SOURCE=, length-parameter checks, polymorphic deallocation, and no-finalization cleanup for intermediate results.

## Important APIs/Data Structures
- Uses `Descriptor`, `TypeCategory`, `SubscriptValue`, and `typeInfo::DerivedType` from descriptor/type metadata.
- Initialization APIs: `AllocatableInitIntrinsic`, `AllocatableInitCharacter`, `AllocatableInitDerived`, plus `ForAllocate` variants that skip initialization when already allocated.
- Shape/type-parameter setup APIs: `AllocatableApplyMold`, `AllocatableSetBounds`, `AllocatableSetCoBounds`, and `AllocatableSetDerivedLength`.
- Validation/status APIs: `AllocatableCheckAllocated`, `AllocatableCheckLengthParameter`.
- Lifetime APIs: `AllocatableAllocate`, `AllocatableAllocateSource`, `MoveAlloc`, `AllocatableDeallocate`, `AllocatableDeallocatePolymorphic`, and `AllocatableDeallocateNoFinal`.

## Control Flow
Lowering first initializes an uninitialized descriptor, optionally checks allocation state for `STAT=`, applies MOLD or sets explicit bounds/cobounds/length parameters, validates explicit type-spec length matches, then calls allocation. Deallocation finalizes and releases payloads, leaving the descriptor reusable; `MoveAlloc` transfers allocation ownership from source to destination. Device builds route allocation copy behavior through wrapper memcpy functions, while host builds default to runtime `memcpy`.

## Dependencies
Includes `descriptor-consts.h`, `entry-names.h`, and `freestanding-tools.h`. The interface depends on the runtime descriptor ABI, generated entry-name decoration, and host/device-safe memory-copy typedefs.

## Integration Points
This is a lowering-facing ABI for Fortran `ALLOCATE`, `DEALLOCATE`, `MOVE_ALLOC`, allocatable assignment support, and descriptor setup for allocatable entities. It integrates with derived-type runtime metadata for finalization/default initialization and with coarray validation/synchronization as noted by the API comments.

## Risks
The caller must obey descriptor state ordering: using an uninitialized descriptor or mutating bounds after allocation is unsafe. Length-parameter mismatches, polymorphic dynamic type reset, coarray state, and `STAT=`/`ERRMSG=` handling are subtle. Host/device conditional memcpy defaults must remain compatible with offload builds.

## Test/Build Signals
Build signals include successful C++ compilation in host and `RT_DEVICE_COMPILATION` modes and stable linkage of all `RTDECL` symbols. Runtime tests should exercise intrinsic, character, and derived allocatables; MOLD/SOURCE allocation; `STAT=` failures; polymorphic deallocation; finalization; and `MOVE_ALLOC` edge cases.
