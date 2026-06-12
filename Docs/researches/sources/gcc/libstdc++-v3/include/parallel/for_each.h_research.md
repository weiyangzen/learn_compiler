# Research: sources/gcc/libstdc++-v3/include/parallel/for_each.h

## Purpose
This header is the dispatch layer for embarrassingly parallel algorithms such as `for_each`, `transform`, and related reductions. It selects one execution backend based on the requested `_Parallelism` tag.

## Important APIs/data structures
- `__for_each_template_random_access(...)`: backend selector for random-access iterators.
- Supported backends named in the dispatch:
  - `__for_each_template_random_access_ed`
  - `__for_each_template_random_access_omp_loop`
  - `__for_each_template_random_access_omp_loop_static`
  - `__for_each_template_random_access_workstealing`

## Control flow
- Checks `__parallelism_tag`.
- Dispatches to equal-splitting (`parallel_balanced`/ED), OpenMP dynamic loop, OpenMP static loop, or work-stealing variants.
- Returns the user functor after backend execution.
- Contains a fallback assertion path if an unknown tag is encountered.

## Dependencies
- `parallel/settings.h`
- `parallel/par_loop.h`
- `parallel/omp_loop.h`
- `parallel/workstealing.h`

## Integration points
- Works with selector functors from `for_each_selectors.h`.
- Uses concrete backend implementations from `par_loop.h`, `omp_loop.h`, and work-stealing infrastructure outside this subset.

## Risks
- Tag/backend mismatch can silently change scheduling and reduction behavior.
- The static-loop backend is included by comment but this snapshot dispatch text appears to route both OpenMP cases to the dynamic helper in one branch listing; downstream code should confirm the intended selector path.

## Test/build signals
- Compile-time signal depends on all selected backends being available.
- Runtime coverage should exercise each `_Parallelism` mode because this file itself only dispatches.
