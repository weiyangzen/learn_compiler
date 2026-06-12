# Research: sources/gcc/libstdc++-v3/include/parallel/par_loop.h

## Purpose
This header implements a manually partitioned random-access loop backend that splits work evenly across threads rather than relying on OpenMP loop scheduling. It is the balanced/equal-distribution executor used by `for_each`-style algorithms.

## Important APIs/data structures
- `__for_each_template_random_access_ed(...)`
- Per-thread result storage allocated via raw operator new
- Per-thread construction flags: `bool* __constructed`
- Split helper: `__equally_split_point`

## Control flow
- Computes total length and bounded thread count.
- Enters an OpenMP parallel region.
- A single thread allocates raw storage for per-thread results and a construction bitmap.
- Each thread computes its own `[start, stop)` range via `__equally_split_point`.
- Non-empty ranges initialize a local reduction seed from the first processed element, then fold the rest sequentially.
- Constructed thread results are copied into shared raw storage.
- After the parallel region, the caller output is reduced over constructed thread results, destructing them manually.
- Sets `__f._M_finish_iterator` to the end and frees raw storage.

## Dependencies
- `<omp.h>`
- `parallel/settings.h`
- `parallel/base.h`
- `parallel/equally_split.h`

## Integration points
- Selected by `for_each.h` for the equal-split/ED backend.
- Shares selector/reduction protocol with the OpenMP loop backends.

## Risks
- Manual memory management and placement new make exception safety fragile.
- `__bound` is unused in the visible implementation.
- Reduction initialization assumes non-empty chunks can seed from the first processed element rather than `__base`.

## Test/build signals
- Strong runtime signal for correctness because empty-chunk handling, manual destruction, and reductions are all exercised.
- Requires OpenMP-enabled compilation.
