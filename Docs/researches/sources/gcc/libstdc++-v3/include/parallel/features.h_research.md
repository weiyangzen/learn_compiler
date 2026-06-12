# Research: sources/gcc/libstdc++-v3/include/parallel/features.h

## Purpose
This header is the feature gate table for parallel-mode algorithm variants. It lets a build include or exclude specific implementations to control binary size and compile time.

## Important APIs/data structures
- Sort toggles: `_GLIBCXX_MERGESORT`, `_GLIBCXX_QUICKSORT`, `_GLIBCXX_BAL_QUICKSORT`
- Find toggles: `_GLIBCXX_FIND_GROWING_BLOCKS`, `_GLIBCXX_FIND_CONSTANT_SIZE_BLOCKS`, `_GLIBCXX_FIND_EQUAL_SPLIT`
- Tree toggles: `_GLIBCXX_TREE_INITIAL_SPLITTING`, `_GLIBCXX_TREE_DYNAMIC_BALANCING`, `_GLIBCXX_TREE_FULL_COPY`

## Control flow
- Entirely preprocessor-driven.
- Each macro defaults to `1` only if not already defined by the build.

## Dependencies
- No additional headers besides the include guard.

## Integration points
- `find.h` conditionally compiles each `__find_template` backend under the find macros.
- Parallel sort frontends elsewhere use the sort macros to decide which implementations are available.

## Risks
- Inconsistent macro settings across translation units can lead to mismatched availability or code shape.
- Disabling a variant can remove algorithm fallbacks expected by tuning settings at runtime.

## Test/build signals
- Compile-time build surface only.
- Effective coverage depends on whether callers exercise all enabled variants in tests.
