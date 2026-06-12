# Research: sources/llvm-project/libcxx/include/__memory/allocate_at_least.h

## Purpose
Provides libc++ internal allocation-at-least support with a stable internal result type across standard modes.

## Important APIs/Data Structures
Defines `__allocation_result<_Pointer, _SizeT>` with `ptr` and `count`, plus `__allocate_at_least(_Alloc&, size_t)`.

## Control Flow
In C++23 and later, it calls `allocator_traits<_Alloc>::allocate_at_least` and adapts the result. In earlier modes, it calls `allocate(n)` and reports `count == n`.

## Dependencies
Depends on `allocator_traits` and `size_t`.

## Integration Points
Used by containers that can exploit over-allocation while keeping pre-C++23 fallback behavior.

## Risks
Callers must deallocate with the reported count if required by allocator semantics. The pre-C++23 path cannot observe allocator-specific larger allocations.

## Test/Build Signals
Cover C++23 custom allocator `allocate_at_least`, fallback allocation, CTAD for result wrappers, and container deallocation counts.
