# Research: sources/llvm-project/flang/include/flang/Runtime/derived-api.h

## Purpose
Declares lowering-facing operations for local derived-type objects, including initialization, clone initialization, destruction, finalization, assignment, and dynamic type relationship inquiries.

## Important APIs/Data Structures
- Uses `Descriptor` for objects and `typeInfo::DerivedType` for runtime type metadata.
- Lifetime APIs: `Initialize`, `InitializeClone`, `Destroy`, `Finalize`, and `DestroyWithoutFinalization`.
- Assignment API: `Assign` for intrinsic or defined assignment with scalar expansion but no type conversion.
- Type inquiries: `ClassIs`, `SameTypeAs`, and `ExtendsTypeOf`.

## Control Flow
For local variables, lowering initializes descriptors, calls initialization for default/automatic components, and later calls finalization or destruction paths. Clone initialization mirrors allocated allocatable members. Type inquiry calls inspect descriptor dynamic type metadata against derived type metadata.

## Dependencies
Includes `entry-names.h` and forward-declares descriptor and derived type metadata classes.

## Integration Points
Used by lowering for local derived-type variables, `SELECT TYPE`, `SAME_TYPE_AS`, `EXTENDS_TYPE_OF`, and derived-type assignment paths. Pointer and allocatable allocate/deallocate paths perform their own initialization/finalization and should not use these local-variable APIs for that purpose.

## Risks
Calling these APIs on pointer/allocatable allocation paths can double-initialize or double-finalize. `DestroyWithoutFinalization` is intentionally different from `Destroy`/`Finalize` and must only be used when finalization is not required. Descriptor non-null and initialization assumptions are caller obligations.

## Test/Build Signals
Tests should cover default component initialization, automatic components, clone allocation of allocatable members, finalizers, defined assignment, and dynamic type relationship intrinsics. Build signals include stable linkage of all C ABI entry points.
