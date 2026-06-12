# Research: sources/llvm-project/libcxx/include/__memory/allocator_arg_t.h

## Purpose
Defines allocator-aware construction tags and helper dispatch for uses-allocator construction.

## Important APIs/Data Structures
Provides `allocator_arg_t`, the global `allocator_arg`, `__uses_alloc_ctor`, and `__user_alloc_construct_impl` overloads for no allocator, leading allocator tag, or trailing allocator construction.

## Control Flow
`__uses_alloc_ctor` computes an integral code from `uses_allocator` and constructibility. Construction helpers placement-new the target with either original arguments, `allocator_arg, alloc, args...`, or `args..., alloc`.

## Dependencies
Uses `uses_allocator`, constructibility traits, `remove_cvref`, integral constants, and forwarding.

## Integration Points
Used by allocator-aware containers, tuple/pair construction, and other library internals that must honor standard allocator construction forms.

## Risks
Incorrect dispatch changes overload selection for allocator-aware user types. The helpers currently take allocators as const in noted FIXME paths.

## Test/Build Signals
Test all three construction forms, allocator propagation into nested objects, C++03 exclusions, and constexpr/global tag linkage by standard mode.
