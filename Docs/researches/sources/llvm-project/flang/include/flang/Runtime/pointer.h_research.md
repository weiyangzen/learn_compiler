# Research: sources/llvm-project/flang/include/flang/Runtime/pointer.h

## Purpose
Declares runtime support for Fortran data pointer initialization, bounds/type-parameter setup, association, allocation, deallocation, and `ASSOCIATED` inquiries.

## Important APIs/Data Structures
- Nullification APIs: `PointerNullifyIntrinsic`, `PointerNullifyCharacter`, and `PointerNullifyDerived`.
- Setup APIs: `PointerSetBounds`, `PointerSetCoBounds`, `PointerSetDerivedLength`, and `PointerApplyMold`.
- Association APIs: `PointerAssociateScalar`, `PointerAssociate`, `PointerAssociateLowerBounds`, `PointerAssociateRemapping`, and `PointerAssociateRemappingMonomorphic`.
- Allocation APIs: `PointerCheckLengthParameter`, `PointerAllocate`, `PointerAllocateSource`, `PointerDeallocate`, and `PointerDeallocatePolymorphic`.
- Inquiry/validation APIs: `PointerIsAssociated`, `PointerIsAssociatedWith`, `AllocateValidatedPointerPayload`, and `ValidatePointerPayload`.

## Control Flow
Lowering initializes or nullifies pointer descriptors, optionally sets bounds/cobounds and length parameters, then either associates them with targets or allocates payloads. Deallocation finalizes as needed and returns descriptors to a disassociated state. `ASSOCIATED` calls query descriptor association and optional target equality.

## Dependencies
Includes `descriptor-consts.h`, `entry-names.h`, and `freestanding-tools.h`. Uses `ISO::CFI_cdesc_t` for payload validation.

## Integration Points
Used by pointer assignment, `NULLIFY`, pointer `ALLOCATE`/`DEALLOCATE`, MOLD/SOURCE allocation, bounds remapping, polymorphic pointer handling, and `ASSOCIATED`. It parallels allocatable APIs but with pointer-specific association and validation semantics.

## Risks
Pointer descriptor state is more permissive than allocatables, so erroneous deallocation and stale association are risks. Bounds remapping requires contiguity and rank constraints. Validation words after allocated payloads must remain synchronized with allocation/deallocation implementation.

## Test/Build Signals
Tests should cover nullification by type category, scalar and array association, lower-bound remapping, bounds remapping, monomorphic association to polymorphic targets, pointer allocation/source allocation, invalid deallocation detection, polymorphic deallocation, and `ASSOCIATED(pointer,target)`.
