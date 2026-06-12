# Research: sources/llvm-project/libcxx/include/__memory_resource/polymorphic_allocator.h

## Purpose

Implements `std::pmr::polymorphic_allocator`, the allocator facade that routes typed allocation and construction through a runtime `memory_resource` pointer.

## Important APIs/data structures

Important APIs are constructors, converting constructor, deleted assignment, `allocate`, `deallocate`, C++20 `allocate_object`, `deallocate_object`, `new_object`, `delete_object`, `construct`, `destroy`, `select_on_container_copy_construction`, `resource`, and equality operators. Internal helpers transform uses-allocator constructor tuples for leading or trailing allocator forms.

## Control flow

Default construction uses `get_default_resource`; explicit construction stores the supplied resource pointer. Allocation multiplies element count by `sizeof(T)` and calls resource `allocate` with `alignof(T)`. Construction dispatches through uses-allocator rules, with special pair handling in older modes. Object helpers allocate storage, construct, and roll back allocation if construction fails.

## Dependencies

Depends on `memory_resource`, allocator traits concepts, uses-allocator construction, tuple utilities, construct/destroy helpers, type traits, and PMR availability macros.

## Integration points

This is the allocator type used by PMR containers and aliases. It bridges standard allocator-aware container APIs to arbitrary `memory_resource` implementations.

## Risks

Overflow in count-to-byte conversion, null resource pointers, allocator construction overload selection, and exception rollback are key risks. Equality must compare resource semantics, not allocator object addresses.

## Test/build signals

Build signals include PMR container tests, allocator traits conformance, uses-allocator construction tests, and C++20 object helper tests. Runtime signals include custom resource byte/alignment observation, rollback on throwing constructors, default-resource selection on copy construction, and resource equality behavior.
