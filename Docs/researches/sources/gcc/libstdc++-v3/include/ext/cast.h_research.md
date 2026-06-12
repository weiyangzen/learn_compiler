# Research: sources/gcc/libstdc++-v3/include/ext/cast.h

## Purpose
This internal header provides pointer-cast helpers that work for both raw pointers and libstdc++ "fancy" pointer types. It lets containers and allocator support code perform standard cast operations without assuming raw pointers.

## Important APIs/Data Structures
- `_Caster<_ToType>`: maps a destination pointer wrapper to its underlying raw pointer type.
- Specialization `_Caster<_ToType*>`: keeps raw pointers unchanged.
- `__static_pointer_cast`, `__dynamic_pointer_cast`, `__const_pointer_cast`, `__reinterpret_pointer_cast`: overloaded for both fancy-pointer sources and raw-pointer sources.

## Control Flow
- For fancy-pointer sources, each cast extracts the underlying raw pointer through `get()`, applies the corresponding C++ cast to the raw pointer type named by `_Caster`, and then reconstructs the destination pointer wrapper.
- For raw-pointer sources, the helper simply casts the raw pointer and constructs the destination pointer type from it.
- There is no runtime branching beyond the actual cast semantics.

## Dependencies
- No explicit includes in this header; it assumes surrounding libstdc++ infrastructure provides macros and any fancy pointer types that satisfy the documented requirements.

## Integration Points
- Intended to be included by `ext/pointer.h` and by code that needs generic pointer adaptation for containers and allocators.
- Complements allocators such as `_ExtPtr_allocator` and traits wrappers that operate on non-standard pointer types.

## Risks
- The helpers assume fancy pointers expose `element_type`, `get()`, and a constructor from the underlying raw pointer. Non-conforming pointer wrappers will fail to compile.
- `dynamic_cast` and `reinterpret_cast` preserve all their usual C++ risks; this header only generalizes the wrapper mechanics.
- Because this is an internal header, external direct use can create brittle dependencies on undocumented pointer-wrapper contracts.

## Test/Build Signals
- The most relevant signal is successful compilation and execution with containers instantiated on fancy pointer allocators.
- Type-system failures are compile-time by design; there is almost no runtime logic here.
