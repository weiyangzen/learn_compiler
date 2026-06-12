# Research: sources/llvm-project/libcxx/include/__memory/allocator_traits.h

## Purpose
Implements `std::allocator_traits`, the standard adapter layer between containers and allocator types.

## Important APIs/Data Structures
Provides detection aliases for allocator member types, pointer rebinding helpers, `allocation_result` in C++23, `__allocator_traits_base`, the `allocator_traits<_Alloc>` class, `__check_valid_allocator`, and insertability traits.

## Control Flow
Type aliases select allocator-provided members or standard defaults. Static member functions call allocator hooks when present, otherwise fall back to `allocate`, `construct_at`, `destroy_at`, computed `max_size`, or returning the allocator unchanged.

## Dependencies
Uses detection idioms, pointer traits, construct/destroy helpers, type traits, forwarding, and numeric limits.

## Integration Points
Every standard container allocator path depends on this file. `std::allocator` has a specialized base with known pointer and propagation traits.

## Risks
SFINAE and fallback choices are central compatibility points for custom allocators. Rebind validation can break nonconforming allocators intentionally.

## Test/Build Signals
Cover custom allocators with and without optional members, fancy pointers, C++23 `allocate_at_least`, construction/destroy fallbacks, max-size fallbacks, propagation traits, and C++03 compatibility branches.
