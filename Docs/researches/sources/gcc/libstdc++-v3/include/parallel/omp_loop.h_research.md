# Research: sources/gcc/libstdc++-v3/include/parallel/omp_loop.h

## Purpose
This header implements an embarrassingly parallel random-access loop backend using OpenMP `for` with dynamic scheduling. It is a generic executor for selectors and reductions used by `for_each`-family algorithms.

## Important APIs/data structures
- `__for_each_template_random_access_omp_loop(...)`
- Per-thread partial storage: `_Result* __thread_results`
- Runtime chunk size source: `_Settings::get().workstealing_chunk_size`

## Control flow
- Computes `__length` and bounds thread count with `min(__get_max_threads(), __length)`.
- Enters an OpenMP parallel region.
- A single thread allocates and zero-initializes `__thread_results`.
- `#pragma omp for schedule(dynamic, chunk)` distributes element positions.
- Each thread reduces its local selector outputs into its own slot.
- After the parallel region, the caller-visible output is reduced across thread slots.
- Updates `__f._M_finish_iterator` to the logical end and returns the user functor.

## Dependencies
- `<omp.h>`
- `parallel/settings.h`
- `parallel/basic_iterator.h`
- `parallel/base.h`

## Integration points
- Invoked from `for_each.h` when the `_Parallelism` tag selects `parallel_omp_loop`.
- Works with selectors from `for_each_selectors.h` and reductions supplied by callers.

## Risks
- `__base` and `__bound` parameters are accepted but not used in the visible implementation, so callers relying on bounded processing or neutral-element initialization must verify higher-level behavior.
- Requires selectors/reductions to be safe for parallel independent application plus post-reduction.
- Dynamic scheduling can add overhead for very small workloads.

## Test/build signals
- Requires OpenMP-enabled builds.
- Runtime verification should cover reduction correctness and finish-iterator propagation.
