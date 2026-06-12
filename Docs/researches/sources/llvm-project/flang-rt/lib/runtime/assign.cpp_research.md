# Research: sources/llvm-project/flang-rt/lib/runtime/assign.cpp

## Purpose
Implements flang runtime assignment for descriptors, including intrinsic assignment, allocatable reallocation, polymorphic left-hand sides, character padding/truncation, defined assignment, derived-type component assignment, copy-in/copy-out temporaries, and allocate-from-source scalar expansion.

## Important APIs/data structures
Exports `Assign`, `DoFromSourceAssign`, and C ABI entry points `RTDEF(Assign)`, `RTDEF(AssignTemporary)`, `RTDEF(CopyInAssign)`, `RTDEF(CopyOutAssign)`, `RTDEF(AssignExplicitLengthCharacter)`, and `RTDEF(AssignPolymorphic)`. Core state lives in `Descriptor`, `DescriptorAddendum`, `typeInfo::DerivedType`, `typeInfo::SpecialBinding`, `AssignTicket`, `DerivedAssignTicket`, and `WorkQueue`. Assignment flags such as `MaybeReallocate`, `NeedFinalization`, `PolymorphicLHS`, `UpdateLHSBounds`, and `ComponentCanBeDefinedAssignment` control semantic variants.

## Control flow
`Assign` creates a `WorkQueue` and starts an `AssignTicket`. `AssignTicket::Begin` decides whether the LHS must be finalized, destroyed, deallocated, reallocated, or protected from aliasing by a temporary. `Continue` allocates if needed, dispatches defined assignment when applicable, validates element counts and type/size compatibility, then performs raw memmove, blank-padded character assignment, or recursive derived assignment. `DerivedAssignTicket` walks components and recurses for derived, allocatable, automatic, pointer, and procedure-pointer components.

## Dependencies
Uses `assign-impl.h`, `derived.h`, descriptor/type-info metadata, `stat.h`, `terminator.h`, `tools.h`, `work-queue.h`, and optional CUDA/device memmove hooks supplied through `MemmoveFct`.

## Integration points
Called by generated Fortran assignment lowering, allocate-with-source paths, temporary copy-in/copy-out lowering, and recursive derived-type lifecycle code. It coordinates with `derived.cpp` for initialization/finalization/destruction and with `copy.cpp` for deep-copy-adjacent behavior.

## Risks
Aliasing and descriptor/storage overlap are subtle; missing a temporary can corrupt allocatable or pointer components. Reallocation rules depend on flags, dynamic type, LEN parameters, and bounds. Defined assignment dispatch relies on type metadata matching the actual descriptor layout. Character padding and truncation must preserve byte counts across character kinds.

## Test/build signals
Strong tests should cover allocatable reallocation, polymorphic assignment, dynamic LEN parameters, scalar expansion, self-overlap array sections, finalizable derived types, defined scalar/elemental assignment, and character length mismatch. No local build or test was run for this research note.
