# Research: sources/llvm-project/libcxx/include/__new/allocate.h

## Purpose

Provides libc++ internal typed allocation and deallocation wrappers around compiler builtins for use in headers that need raw storage.

## Important APIs/data structures

Defines `__libcpp_allocate<T>(__element_count, size_t align)`, `__libcpp_deallocate<T>(T*, __element_count, size_t align)`, and `__libcpp_deallocate_unsized<T>(T*, size_t align)`. Over-aligned versions pass `align_val_t` when aligned allocation is available.

## Control flow

Allocation computes the byte size from element count and calls `__builtin_operator_new`, using aligned overloads when enabled. Deallocation computes the byte size for sized delete when configured and calls `__builtin_operator_delete`, again selecting aligned forms as needed.

## Dependencies

Depends on element-count helpers, `align_val_t`, allocation feature macros, and compiler builtin operator new/delete support.

## Integration points

Used by libc++ containers and memory utilities that need allocation without going through user-replaceable spelling in ways that would inhibit compiler optimizations.

## Risks

Byte-size multiplication, sized-deallocation gating, and alignment forwarding must match allocation exactly. Mismatched new/delete forms can corrupt allocators or miss replacement hooks expected by the implementation.

## Test/build signals

Build signals include configurations with and without aligned and sized deallocation. Runtime signals include correct allocation for over-aligned types, sanitizer-clean deallocation, and no size mismatch reports in allocator instrumentation.
