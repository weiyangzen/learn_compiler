# Research: sources/linux/include/linux/container_of.h

## Purpose
Defines the kernel's standard macro for recovering an enclosing structure pointer from a member pointer.

## Important APIs/Data Structures
`typeof_member(T, m)` obtains the type of a member. `container_of(ptr, type, member)` validates that `ptr` points to the named member type or to `void`, then subtracts `offsetof(type, member)`. `container_of_const(ptr, type, member)` preserves constness for const member pointers using `_Generic`.

## Control Flow
There is no runtime control flow beyond pointer arithmetic in generated code. Compile-time type checks use `static_assert()` and `__same_type()` to catch incorrect member pointer types.

## Dependencies
The header depends on `linux/build_bug.h` and `linux/stddef.h` for compile-time assertions and `offsetof()`.

## Integration Points
This macro is foundational for list entries, embedded device objects, work structs, kobjects, RCU objects, and most kernel object models that embed common nodes inside subsystem-specific structs.

## Risks
Misuse can produce invalid pointers despite compile-time checks, especially with wrong object lifetime, flexible arrays, or member pointers not actually embedded in the expected object. Const preservation matters because dropping const can hide accidental mutation.

## Test/Build Signals
Compile-time coverage comes from widespread kernel use. Focused tests should verify type mismatch failures, `void *` compatibility, const-pointer preservation, and correct behavior for typical embedded-node patterns.
