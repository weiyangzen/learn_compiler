# Research: sources/gcc/libstdc++-v3/include/parallel/compiletime_settings.h

## Purpose
This header defines compile-time switches for verbosity, assertions, and a few algorithm-tuning toggles. It is the macro-level configuration surface used across the GNU parallel extension.

## Important APIs/data structures
- `_GLIBCXX_VERBOSE_LEVEL`
- `_GLIBCXX_CALL(__n)`: optional function-entry tracing macro.
- `_GLIBCXX_SCALE_DOWN_FPU`
- `_GLIBCXX_PARALLEL_ASSERTIONS`
- `_GLIBCXX_RANDOM_SHUFFLE_CONSIDER_L1`
- `_GLIBCXX_RANDOM_SHUFFLE_CONSIDER_TLB`

## Control flow
- Pure preprocessor control flow.
- `_GLIBCXX_CALL` expands either to nothing or a `printf` trace using `__PRETTY_FUNCTION__`, `omp_get_thread_num()`, and `__get_max_threads()`.
- The other switches define default values only when callers have not pre-defined them.

## Dependencies
- `<cstdio>`
- Implicitly expects OpenMP symbols if verbose logging level 1 is enabled.

## Integration points
- `_GLIBCXX_CALL` appears throughout algorithm headers such as `merge.h`, `find.h`, `multiway_merge.h`, and `multiway_mergesort.h`.
- `_GLIBCXX_PARALLEL_ASSERTIONS` gates debug checks in `base.h`, `balanced_quicksort.h`, `losertree.h`, and `multiway_merge.h`.

## Risks
- The level-1 tracing macro appears malformed in this snapshot (`%__s` instead of `%s`), so enabling it may expose formatting issues.
- Assertion-heavy builds can significantly change performance characteristics.
- Macro-based configuration can create inconsistent behavior across translation units if compilation flags differ.

## Test/build signals
- Compile-time signal only; successful preprocessing determines behavior.
- Debug builds can validate more invariants when `_GLIBCXX_PARALLEL_ASSERTIONS` is nonzero.
