# Research: sources/gcc/libstdc++-v3/include/pstl/parallel_backend_tbb.h

## Purpose
This header implements the TBB-backed PSTL parallel backend. It supplies concrete scheduling, reduction, scan, sort, merge, and invoke primitives that higher PSTL layers use through the uniform `__par_backend` interface.

## Important APIs/data structures
- `__buffer` backed by `tbb::tbb_allocator`.
- Simple wrappers around `tbb::parallel_for`, `tbb::parallel_reduce`, `tbb::parallel_scan`, and `tbb::parallel_invoke`.
- Stateful helper bodies `__par_trans_red_body` and `__trans_scan_body` for generalized reductions and scans.
- A substantial custom task framework (`__task`, `__func_task`, `__root_task`) with dual implementations for older and newer TBB APIs.
- Parallel sort/merge task types `__merge_func`, `__stable_sort_func`, and `__merge_func_static`.

## Control flow
- Front-end backend calls isolate TBB execution inside `tbb::this_task_arena::isolate`.
- Transform-reduce and transform-scan create body objects that accumulate partial sums and combine them through TBB range splitting and joins.
- Stable sort builds a recursive task tree: split until a cutoff, leaf-sort subranges, then merge with custom continuation tasks that manage movement between original storage and scratch buffers.

## Dependencies
- Includes `parallel_backend_utils.h` plus a minimal TBB subset: blocked ranges, parallel algorithms, task arena, allocator, and task support.
- Requires `TBB_INTERFACE_VERSION >= 10000`; otherwise preprocessing fails with an error.
- Uses extensive standard-library support such as `std::advance`, `std::upper_bound`, `std::lower_bound`, `std::move`, `std::is_sorted`, and iterator traits.

## Integration points
- Provides the real parallel implementation targeted by `parallel_backend.h` when `_PSTL_PAR_BACKEND_TBB` is defined.
- Consumed indirectly by `parallel_impl.h`, `numeric_impl.h`, and any PSTL pattern implementation that calls `__par_backend::*`.
- The custom merge and stable-sort infrastructure integrates closely with `parallel_backend_utils.h` helpers for destruction and move-merge behavior.

## Risks
- This is the most complex file in the subset, with hand-rolled task orchestration and version-dependent TBB abstractions, so maintenance and portability risk are high.
- Scratch-buffer ownership, move-vs-construct decisions, and cleanup sequencing during parallel merge/sort are all subtle object-lifetime hazards.
- Cancellation and task-context APIs differ across TBB versions; the compatibility layer must stay aligned with upstream TBB changes.

## Test/build signals
- Very strong build signal: it requires a modern TBB and exercises both API compatibility shims and deep template instantiations.
- The explicit sort and merge cutoffs (`_PSTL_MERGE_CUT_OFF`, `_PSTL_STABLE_SORT_CUT_OFF`) identify natural thresholds for performance and functional tests.
- Because much of the logic is header-only and task-heavy, compile tests alone are insufficient; runtime tests are needed for ordering, cleanup, and stability guarantees.
