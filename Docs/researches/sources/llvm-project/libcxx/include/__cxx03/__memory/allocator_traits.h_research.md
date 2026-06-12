# Research: sources/llvm-project/libcxx/include/__cxx03/__memory/allocator_traits.h

## Purpose
Implements `std::allocator_traits` and libc++ allocator concept probes for the C++03 header tree.

## Important APIs/Data Structures
Important APIs include detected aliases for `pointer`, `const_pointer`, `void_pointer`, `size_type`, `difference_type`, propagation traits, `is_always_equal`, `rebind_alloc`, `rebind_traits`, static `allocate`, `deallocate`, `construct`, `destroy`, `max_size`, and `select_on_container_copy_construction`. Internal probes such as `__has_construct`, `__has_destroy`, and C++17 insertability checks support containers.

## Control Flow
The traits class detects allocator-provided members with SFINAE, otherwise synthesizes defaults through raw pointers, `pointer_traits`, unsigned difference types, and `is_empty`. Operational functions call allocator members when present, and fall back to `__construct_at`, `__destroy_at`, numeric max-size computation, or returning the original allocator.

## Dependencies
Depends on construction and pointer traits, several type traits, `declval`, forwarding, `cstddef`, and `limits`.

## Integration Points
This is the main allocator abstraction layer for libc++ containers, smart pointers, uninitialized algorithms, temporary values, and memory guards.

## Risks
SFINAE detection must distinguish missing members from ill-formed allocator APIs while preserving standard fallback behavior. Any change to propagation or rebind logic affects container copy/move/swap semantics and ABI-sensitive allocator support.

## Test/Build Signals
Build signals are successful instantiation for standard, minimal, stateful, and fancy-pointer allocators. Test signals include all fallback aliases, allocator-provided overloads, construct/destroy dispatch, max-size fallback, select-on-copy behavior, propagation traits, invalid allocator diagnostics, and C++17 move/copy insertability probes.
