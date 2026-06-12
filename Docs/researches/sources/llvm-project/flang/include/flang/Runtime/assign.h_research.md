# Research: sources/llvm-project/flang/include/flang/Runtime/assign.h

## Purpose
Declares runtime support for Fortran assignment cases that need more than a direct store, including allocatable assignment, polymorphic assignment, derived-type assignment with finalization or defined assignment, and explicit-length character assignment.

## Important APIs/Data Structures
- `AssignFlags` encodes lowering decisions such as `MaybeReallocate`, `NeedFinalization`, `CanBeDefinedAssignment`, `ExplicitLengthCharacterLHS`, `PolymorphicLHS`, `DeallocateLHS`, and `UpdateLHSBounds`.
- Internal C++ `Assign(Descriptor &, const Descriptor &, Terminator &, int, MemmoveFct)` supports host/device memmove selection.
- External APIs: `Assign`, `AssignTemporary`, `CopyInAssign`, `CopyOutAssign`, `AssignExplicitLengthCharacter`, and `AssignPolymorphic`.

## Control Flow
Lowering chooses the most specific entry point based on the assignment category. General assignment may finalize, reallocate, update bounds, and invoke defined assignment according to flags. Temporary assignment bypasses finalization, defined assignment, and allocatable reallocation. Copy-in/copy-out establishes and destroys temporary allocatable descriptors around value copies.

## Dependencies
Includes `entry-names.h` and `freestanding-tools.h`; forward-declares `Descriptor` and `Terminator`. Device builds use `MemmoveWrapper`; host builds use `runtime::memmove`.

## Integration Points
Integrated with semantic/lowering decisions about intrinsic versus defined assignment, allocatable assignment, polymorphic LHS behavior, character length preservation, and derived-type finalization. It also interacts with descriptor lifetime APIs declared in allocatable and derived-type headers.

## Risks
Incorrect flag selection can skip required finalization, incorrectly reallocate, or call defined assignment where intrinsic assignment is required. Polymorphic and explicit-length character cases have distinct semantics and should not be routed through the wrong entry point. Memmove selection must be valid in offload builds.

## Test/Build Signals
Useful tests include allocatable scalar/array assignment with reallocation, explicit-length character truncation and blank fill, derived types with finalizers and allocatable components, defined assignment components, polymorphic whole allocatables, and copy-in/copy-out temporaries. Build signals include link availability for both host and device variants.
