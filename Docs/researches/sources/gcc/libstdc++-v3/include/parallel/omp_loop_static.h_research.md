# Research: sources/gcc/libstdc++-v3/include/parallel/omp_loop_static.h

## Purpose
This header provides the static-scheduling OpenMP backend for embarrassingly parallel random-access loops. It mirrors `omp_loop.h` but uses deterministic static chunk assignment.

## Important APIs/data structures
- `__for_each_template_random_access_omp_loop_static(...)`
- Per-thread partial storage: `_Result* __thread_results`
- Runtime chunk size source: `_Settings::get().workstealing_chunk_size`

## Control flow
- Computes range length and bounded thread count.
- Allocates thread-local result storage in an OpenMP single region.
- Executes `#pragma omp for schedule(static, chunk)` over positions.
- Combines thread-local results into `__output` after the parallel region.
- Sets a finish iterator field before returning the user functor.

## Dependencies
- `<omp.h>`
- `parallel/settings.h`
- `parallel/basic_iterator.h`

## Integration points
- Intended for `for_each.h` dispatch when `parallel_omp_loop_static` is selected.
- Uses the same selector/reduction contract as the dynamic OpenMP backend.

## Risks
- This snapshot writes `__f.finish_iterator` instead of `_M_finish_iterator`, which does not match the base selector field in `for_each_selectors.h`; that is a likely integration bug.
- `__base` and `__bound` are unused here as well.
- Static scheduling can load-balance poorly for irregular per-element work.

## Test/build signals
- Requires OpenMP builds.
- A focused compile/runtime test should confirm selector finish-iterator compatibility because of the field-name mismatch.
