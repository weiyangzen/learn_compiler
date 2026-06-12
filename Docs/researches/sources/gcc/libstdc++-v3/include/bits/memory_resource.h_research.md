# Research: sources/gcc/libstdc++-v3/include/bits/memory_resource.h

## Purpose
`bits/memory_resource.h` implements the core polymorphic memory resource (PMR) abstractions for C++17 and later: the abstract `memory_resource` interface, `pmr::polymorphic_allocator`, and the allocator-traits specialization that lets PMR allocators integrate with standard containers.

## Important APIs/Data Structures
- `pmr::memory_resource` with virtual `do_allocate`, `do_deallocate`, and `do_is_equal`.
- Non-member equality for `memory_resource`.
- `template<typename _Tp> pmr::polymorphic_allocator`.
- Optional C++20 helpers such as `allocate_bytes`, `allocate_object`, `new_object`, and `delete_object`.
- Pair-aware and uses-allocator-aware `construct` support.
- `allocator_traits<pmr::polymorphic_allocator<_Tp>>` specialization.

## Control Flow
- `memory_resource::allocate` forwards to `do_allocate` and returns the resulting raw storage through placement `operator new`; `deallocate` and `is_equal` delegate directly to virtual hooks.
- Default construction of `polymorphic_allocator` fetches the process-wide default resource via `get_default_resource()`.
- `allocate` checks for multiplication overflow before delegating to the underlying resource with byte count and alignment.
- `construct` either forwards directly, injects `allocator_arg`, appends the allocator, or uses `uninitialized_construct_using_allocator`, depending on standard mode and `uses_allocator` analysis.
- `new_object` is exception-safe: it allocates, attempts construction, deallocates on failure, and then rethrows.
- `allocator_traits` mostly forwards operations back into `polymorphic_allocator`, preserving PMR semantics for containers.

## Dependencies
- `<new>` and `<cstddef>` for storage primitives, `size_t`, `max_align_t`, and `byte`.
- `bits/new_throw.h` for allocation overflow reporting.
- `bits/uses_allocator.h` and `bits/uses_allocator_args.h` for allocator-aware construction paths.
- `ext/numeric_traits.h`, `debug/assertions.h`, and `bits/memoryfwd.h`.
- Optional `bits/utility.h` and `<tuple>` for pair construction support when the C++20 helper path is unavailable.

## Integration Points
- This is the core header behind `<memory_resource>` and PMR-aware standard containers.
- `polymorphic_allocator` is the allocator-facing adapter for any concrete `memory_resource` implementation supplied elsewhere in libstdc++ or by users.
- The `allocator_traits` specialization is what makes normal container code consume PMR allocators correctly without container-specific branches.

## Risks
- Correct byte-count and alignment pairing across `allocate`/`deallocate` is essential; mismatches are catastrophic.
- Default-resource global state and cross-resource equality semantics are subtle and can affect container propagation behavior.
- Construction logic for allocator-aware pairs is intricate and standard-version-dependent.
- ABI constraints are visible in places like `allocate_at_least`, which intentionally cannot over-deliver through `polymorphic_allocator`.

## Test/Build Signals
- Key tests include overflow rejection, alignment-sensitive allocation, allocator-aware object construction, pair piecewise construction, and exception safety in `new_object`.
- Container integration tests with PMR vectors/strings/maps are strong end-to-end signals because they exercise both `polymorphic_allocator` and `allocator_traits`.
- The header is only active for C++17+, so language-mode coverage matters.
