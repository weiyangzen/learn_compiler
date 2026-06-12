# Research: sources/llvm-project/flang-rt/include/flang-rt/runtime/derived.h

## Purpose

`derived.h` declares internal runtime utilities for initializing, finalizing, cloning, and destroying Fortran derived-type objects described by runtime type metadata.

## Important APIs/Data Structures

- `Initialize` performs default component initialization and allocates automatic components.
- `InitializeClone` allocates allocatable members in a clone with bounds matching the original.
- `Finalize` calls final subroutines.
- `Destroy` finalizes and deallocates allocatable or automatic components without deallocating the descriptor itself.
- `HasDynamicComponent` reports descriptors with dynamic derived-type components.

## Control Flow

Callers provide a data descriptor, derived-type metadata, and a terminator. Initialization walks metadata-defined components, while destruction/finalization uses the same metadata to invoke final procedures and deallocate nested dynamic storage.

## Dependencies

It depends on Flang API attributes, freestanding memory-copy tools, `Descriptor`, `Terminator`, and `typeInfo::DerivedType`. Device builds can use wrapper copy functions.

## Integration Points

Descriptor allocation/destruction, assignment, allocate statements, and runtime handling of derived-type temporaries use these declarations to honor Fortran component lifetime rules.

## Risks

Derived-type lifetime rules are complex: finalization order, allocatable bounds cloning, automatic components, and STAT/ERRMSG behavior must match the standard. Device and host copy defaults must remain compatible.

## Test/Build Signals

Tests should cover default initialization, nested allocatables, clone initialization, final subroutine invocation, `STAT=`/`ERRMSG=`, and destruction with and without finalization.
