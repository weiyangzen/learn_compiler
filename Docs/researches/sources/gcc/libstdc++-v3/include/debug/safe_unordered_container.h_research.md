# Research: sources/gcc/libstdc++-v3/include/debug/safe_unordered_container.h

## Purpose
This header provides the CRTP mixin that concrete debug unordered containers use to invalidate tracked iterators correctly. It generalizes the safe-sequence pattern to cover both ordinary iterators and local iterators, including the more complex invalidation behavior around node extraction and merge.

## Important APIs/Data Structures
The main template is `__gnu_debug::_Safe_unordered_container<_Container>`, derived from `_Safe_unordered_container_base`. Important internal APIs are `_M_invalidate_all`, `_M_invalidate_all_if`, `_M_invalidate`, `_M_invalidate_if`, and `_M_invalidate_local_if`. Under C++17 node-handle support, the file also defines `_UContInvalidatePred`, `_UMContInvalidatePred`, and `_UContMergeGuard`, plus helper factories `_S_uc_guard` and `_S_umc_guard` for unique-key and multi-key merge scenarios.

## Control Flow
`_M_invalidate_all` acquires the container mutex and invalidates all non-end global iterators and all non-end local iterators by comparing against `_M_base().cend()` and `_M_base().cend(0)`. `_M_invalidate_all_if` applies a predicate to both iterator families under one lock. `_M_invalidate(victim)` is the targeted path used by concrete containers to invalidate exactly one erased or extracted element. For merge operations, `_UContMergeGuard` snapshots the source size and, on destruction, invalidates source iterators selectively if elements moved out, or fully if exception handling obscures the exact survivor set.

## Dependencies
Direct includes are `debug/assertions.h`, `debug/macros.h`, `debug/functions.h`, and `debug/safe_unordered_base.h`. The actual traversal logic for invalidating iterator lists is deferred to `debug/safe_unordered_container.tcc`.

## Integration Points
This mixin is the unordered analogue of `safe_sequence.h` and is consumed by concrete debug unordered containers elsewhere in libstdc++. It works with `_Safe_local_iterator` for bucket-local traversal and with the base container’s `_M_base()` interface for determining end iterators and matching extracted nodes by key.

## Risks
Unordered containers can invalidate iterators through erase, extract, merge, and rehash, which makes selective invalidation hard. The merge guard is particularly delicate because it tries to preserve unaffected iterators while still remaining exception-safe. Bugs here would likely appear as stale local iterators after merge or overly aggressive invalidation after harmless operations.

## Test/Build Signals
The visible C++17 feature guard around node-extract merge support is an important build signal. The code also shows lock-based invalidation for both ordinary and local iterators, indicating concurrency-sensitive debug behavior. Good tests should cover unique-key and multi-key merge, local iterator invalidation, and exception paths that trigger the conservative full-invalidation fallback.
