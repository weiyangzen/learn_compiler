# Research: sources/gcc/libstdc++-v3/include/pstl/algorithm_impl.h

## Purpose

`algorithm_impl.h` is the core implementation layer for the PSTL algorithm subset declared elsewhere in the libstdc++ PSTL headers. It does not expose public `std::` APIs directly; instead it provides internal `__brick_*` kernels for serial or SIMD-sized work and `__pattern_*` orchestration functions that choose between serial, vectorized, and backend-parallel execution. The file is effectively the execution engine behind most parallel STL algorithm overloads.

## Important APIs/Data Structures

- `__brick_*` functions are the leaf kernels. They usually have two overloads keyed by `std::false_type` and `std::true_type` to distinguish plain serial execution from SIMD-capable random-access execution. Examples include `__brick_any_of`, `__brick_find_if`, `__brick_copy`, `__brick_partition`, `__brick_merge`, `__brick_min_element`, and `__brick_mismatch`.
- `__pattern_*` functions are the main orchestration layer. Generic `_Tag` overloads call the brick directly, while `__parallel_tag<_IsVector>` overloads use backend primitives such as `__parallel_for`, `__parallel_reduce`, `__parallel_find`, `__parallel_or`, `__parallel_merge`, `__parallel_stable_sort`, `__parallel_strict_scan`, and `__parallel_invoke`.
- Reusable traversal helpers (`__pattern_walk1`, `__pattern_walk2`, `__pattern_walk3`, plus `_n` and `_brick` variants) provide the common map-style infrastructure used by many higher-level algorithms.
- `_PartitionRange` is used by parallel `partition` and `stable_partition` to represent a locally partitioned segment as `{begin, pivot, end}` and to merge neighboring partitioned segments.
- `_SetRange` is used by `__parallel_set_op` to carry strict-scan state for set algorithms, including output position, subrange length, and temporary-buffer offset.
- `__BrickCopyConstruct<_IsVector>` is a helper functor used by set algorithms that must construct elements into temporary storage before moving them to the final destination.
- Utility helpers such as `__find_subrange`, `__remove_elements`, `__is_heap_until_local`, `__mismatch_serial`, and `__brick_move_destroy` encapsulate special-case logic reused by multiple algorithm families.

## Control Flow

- The recurring shape is: public overloads in another header choose an execution tag, then call a `__pattern_*` function here, which either dispatches directly to a brick or wraps parallel backend work in `__internal::__except_handler`.
- Serial or non-random-access paths generally defer to the corresponding standard algorithm (`std::any_of`, `std::find_if`, `std::partition`, `std::sort`, `std::set_union`, and many others).
- Vector-enabled brick paths use `__unseq_backend` SIMD helpers such as `__simd_or`, `__simd_walk_1/2/3`, `__simd_first`, `__simd_assign`, `__simd_count`, `__simd_find_first_of`, `__simd_adjacent_find`, `__simd_min_element`, `__simd_minmax_element`, `__simd_partition_copy`, and `__simd_remove_if` when feature macros permit them.
- Parallel paths typically split ranges into subranges and combine local results. Examples:
  - Search-like algorithms (`any_of`, `find_if`, `find_end`, `search`, `search_n`, `find_first_of`, `is_heap_until`, `mismatch`, `lexicographical_compare`) use `__parallel_find` or `__parallel_or` to locate the earliest or latest qualifying range result.
  - Counting and min/minmax operations use `__parallel_reduce`.
  - Mutation and copy-style algorithms use `__parallel_for` or `__parallel_strict_scan` to compute masks, offsets, or output placement.
  - Merge and sort families use backend-specialized merge and stable-sort routines.
- Some nontrivial algorithms are implemented by composition:
  - `find_end` and `search` rely on `__find_subrange`, which first locates candidate positions via `__brick_find_if` and then validates the remainder via `__brick_equal` or `__brick_any_of`.
  - `partition_copy`, `copy_if`, and `remove_if` use mask generation plus scan-style placement to compute compact outputs in parallel.
  - `nth_element` repeatedly calls parallel `partition` around the current pivot until the `nth` position is isolated.
  - Set algorithms share `__parallel_set_op` and `__parallel_set_union_op`, which partition sorted ranges, build temporary outputs in a buffer, and move the results to final storage.
- Several vectorized paths are intentionally incomplete and explicitly fall back to serial standard algorithms, notably parts of `merge`, `inplace_merge`, `unique`, `set_union`, `set_intersection`, `set_difference`, `set_symmetric_difference`, `partition`, and `stable_partition`.

## Dependencies

- Standard headers: `<iterator>`, `<type_traits>`, `<utility>`, `<functional>`, and `<algorithm>`.
- PSTL internal headers:
  - `execution_impl.h` for execution tags and backend selection.
  - `memory_impl.h` for construction, destruction, and move helpers used by merge, set, and temporary-buffer code.
  - `parallel_backend_utils.h`, `parallel_backend.h`, and `parallel_impl.h` for backend algorithms, buffers, and exception/cancellation plumbing.
  - `unseq_backend_simd.h` for SIMD leaf kernels.
- The file depends heavily on macros such as `_PSTL_MONOTONIC_PRESENT`, `_PSTL_UDR_PRESENT`, `_PSTL_ICC_18_OMP_SIMD_BROKEN`, and `_PSTL_PRAGMA_MESSAGE` to enable, disable, or annotate vectorized implementations.

## Integration Points

- This header is the implementation target for the declarations in `glue_algorithm_defs.h` and, in the broader PSTL stack, for the inline public overload definitions that eventually route standard parallel algorithm calls into these internals.
- It consumes the tag types produced by `execution_impl.h`, especially `__serial_tag` and `__parallel_tag<_IsVector>`, so its behavior is tightly coupled to execution-policy and iterator-category selection.
- It also defines the boundary between algorithm semantics and backend capabilities. Backend headers supply work partitioning, reduction, scan, merge, buffer management, cancellation, and exception translation; this file supplies the algorithm-specific decomposition.
- Many algorithms assume random-access iterators for their true parallel fast paths. When the selected tag is serial, the same `__pattern_*` names still work, which gives the higher layers a uniform call surface.

## Risks

- Performance coverage is uneven. A number of vectorized branches are marked unimplemented and silently redirect to serial standard algorithms, so users may see much less speedup than execution-policy selection suggests.
- Parallel code is sensitive to iterator category assumptions. Many fast paths assume random-access iterator arithmetic and could regress badly if callers expect parallel execution on weaker iterators.
- Temporary-buffer-heavy operations such as `inplace_merge`, `partial_sort_copy`, and the set algorithms may have significant memory costs and extra move/construct/destroy traffic.
- The parallel `nth_element` implementation uses repeated partitioning around the first element as pivot, which can create unfavorable behavior for adversarial input distributions compared with more robust pivot strategies.
- Correctness of partition/set/scan algorithms depends on careful offset accounting, buffer ownership, and preserving sorted or partitioned invariants across chunk boundaries. These are the most maintenance-sensitive sections of the file.
- Exception behavior is delegated to `__except_handler`; backend differences in cancellation or propagation could affect observable semantics during failures.

## Test/Build Signals

- This header is header-only template code, so the main build signal is successful instantiation by libstdc++ PSTL users rather than a standalone compile unit.
- The presence of many fallback branches and feature macros indicates the effective behavior depends on build configuration: selected parallel backend, SIMD backend support, and optional feature macros materially change the generated code paths.
- `_PSTL_PRAGMA_MESSAGE("Vectorized algorithm unimplemented, redirected to serial")` appears in several algorithms, which is a direct maintenance signal that some paths are known placeholders rather than optimized implementations.
- The reliance on standard algorithms as the serial baseline is a strong semantic anchor: if higher-layer PSTL tests compare parallel-policy behavior to standard STL semantics, this file is designed to preserve those semantics while varying execution strategy.
