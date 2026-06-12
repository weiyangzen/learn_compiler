# Research: sources/gcc/libstdc++-v3/include/bits/stl_algobase.h

## Purpose
`stl_algobase.h` is libstdc++'s foundational algorithm header for low-level, widely reused sequence operations. It provides the core implementations behind `std::copy`, `std::move`, `std::copy_backward`, `std::fill`, `std::fill_n`, `std::equal`, `std::lexicographical_compare`, `std::mismatch`, `std::lower_bound`, `std::search`, `std::iter_swap`, `std::swap_ranges`, `std::min`, and `std::max`. The file is structured to make these primitives available to higher-level containers and algorithms while aggressively specializing hot paths for pointers, contiguous iterators, character data, debug iterators, deque iterators, and `vector<bool>` bit iterators.

## Important APIs/Data Structures
`__memcmp` wraps `__builtin_memcmp` and falls back to element-wise comparison during constant evaluation, which lets optimized equality and ordering paths remain `constexpr`-compatible.

`iter_swap`, `swap_ranges`, `min`, and `max` are the simple public front doors, but most performance-sensitive logic sits in internal helpers such as `__copy_move_a2`, `__copy_move_backward_a2`, `__copy_n_a`, `__fill_a1`, `__fill_n_a1`, `__equal_aux1`, `__lexicographical_compare_impl`, `__mismatch`, `__lower_bound`, `__find_if`, `__count_if`, `__remove_if`, `__search`, and `__is_permutation`.

The file forward-declares `_Deque_iterator` and `_Bit_iterator` so it can provide overloads and specializations for discontiguous deque storage and packed `vector<bool>` storage without including those full container definitions here.

Type traits and concepts drive most specialization decisions: `__memcpyable`, `__memcmpable`, `__memcpyable_iterators`, `__is_move_iterator`, `__is_memcmp_ordered_with`, iterator category queries, and debug-iterator unwrapping via `std::__niter_base` and `std::__niter_wrap`.

## Control Flow
Copy and move operations follow a layered dispatch chain. Public `copy` and `move` validate iterator concepts and then call `__copy_move_a`. That unwraps normal/debug iterators, forwards to `__copy_move_a1`, and eventually reaches `__copy_move_a2`, where the main branch happens: non-trivial assignment and constant evaluation use element loops, trivially assignable contiguous data can use `__builtin_memmove`, and concept-enabled contiguous iterators use `std::to_address` plus explicit iterator advancement before memmove.

Backward copy/move mirrors the same structure through `__copy_move_backward_a`, but adjusts the destination backward before the memmove path and otherwise iterates from the end toward the front.

Fill operations dispatch from `fill` and `fill_n` into `__fill_a` and `__fill_n_a`. Generic iterator cases assign in a loop, byte-like pointer cases collapse to `__builtin_memset`, and dedicated overload hooks exist for deque and bit iterators.

Equality and ordering first try to reduce work through type-driven shortcuts. `equal` flows into `__equal_aux`, where integer, pointer, or byte-like value types can compare by `memcmp`. `lexicographical_compare` uses `__lexicographical_compare_aux`, which can compare pointer ranges through `memcmp`, otherwise performs element-wise dictionary comparison. C++20 `lexicographical_compare_three_way` adds a similar optimized path for contiguous, memcmp-ordered element types.

Search-style helpers use straightforward iterator loops. `__lower_bound` performs the classic half-interval binary search over a forward range. `__search` handles empty-pattern and single-element fast paths before scanning for the first matching candidate and then checking the remaining pattern. `__is_permutation` first skips equal prefixes, then counts occurrences of each distinct remaining value.

## Dependencies
The header depends on configuration and trait machinery from `bits/c++config.h`, `bits/cpp_type_traits.h`, `ext/type_traits.h`, and `ext/numeric_traits.h`. Iterator primitives come from `bits/stl_iterator_base_types.h`, `bits/stl_iterator_base_funcs.h`, and `bits/stl_iterator.h`. Pair, move support, predefined operator adapters, debug validation, and concept checks come from `bits/stl_pair.h`, `bits/move.h`, `bits/predefined_ops.h`, `debug/debug.h`, and `bits/concept_check.h`.

Language-version branches add `<type_traits>` in C++11, `<bit>` in C++14 for `__bit_width`, and `<compare>` plus `bits/ptr_traits.h` in C++20 for three-way comparison and `std::to_address`.

## Integration Points
This file is effectively the algorithm substrate for the rest of libstdc++. Containers call these algorithms directly for assignment, relocation, comparisons, filling, and searching. The explicit deque and bit-iterator hooks are the main integration points with `bits/stl_deque.h` and `bits/stl_bvector.h`.

The debug iterator overload families preserve compatibility with libstdc++'s checked-iterator mode, while still reusing the same optimized core once wrappers are stripped away.

The optional `#include <parallel/algobase.h>` at the end lets parallel-mode extensions layer on top of the same base API surface without changing callers.

## Risks
The performance model relies on subtle trait predicates being correct. A bad `__memcpyable` or `__memcmpable` decision would silently turn element-wise semantics into raw byte movement or byte comparison, which is only valid for carefully constrained types and iterator categories.

Constant-evaluation branches complicate correctness because optimized raw-memory paths must be bypassed in `constexpr` contexts. That raises the risk of divergence between runtime and constant-evaluated behavior if future edits only update one branch.

Deque and debug iterator overloads are declared here but implemented across container-specific code paths. If those overload sets drift, the generic algorithms can still compile but lose correctness or optimality for discontiguous storage.

The file also has many language-version conditionals. Behavior differs across C++03, C++11, C++14, C++20, and C++23, so regressions can hide in modes that are no longer the primary development target.

## Test/Build Signals
This header is not standalone and exposes no direct build target. Its strongest build signals are broad transitive inclusion and heavy template instantiation pressure: if it breaks, much of the standard library stops compiling.

Feature-test and dialect macros are important coverage signals here: `__cplusplus`, `__cpp_lib_concepts`, `__cpp_lib_three_way_comparison`, `__cpp_lib_is_constant_evaluated`, and `__glibcxx_robust_nonmodifying_seq_ops` all select materially different implementations.

Debug-mode macros such as `__glibcxx_requires_valid_range`, `__glibcxx_requires_can_increment_range`, and `__glibcxx_requires_can_decrement_range` provide additional runtime checking in instrumented builds, which is useful because many optimized paths intentionally bypass ordinary iterator-by-iterator execution.
