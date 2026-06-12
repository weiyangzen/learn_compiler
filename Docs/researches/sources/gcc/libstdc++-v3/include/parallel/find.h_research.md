# Research: sources/gcc/libstdc++-v3/include/parallel/find.h

## Purpose
This header implements the generic parallel search engine used for `find`, `find_if`, `equal`, and related operations. It provides multiple backend strategies and chooses one at runtime from `_Settings::find_algorithm`.

## Important APIs/data structures
- Main dispatcher: `__find_template(__begin1, __end1, __begin2, __pred, __selector)`
- Backends:
  - `__find_template(..., equal_split_tag)`
  - `__find_template(..., growing_blocks_tag)`
  - `__find_template(..., constant_size_blocks_tag)`
- Shared state:
  - `__result` as lowest found position
  - `omp_lock_t __result_lock`
  - dynamic block cursor `__next_block_start`
  - border array for equal splitting

## Control flow
- Dispatcher switches on `_Settings::get().find_algorithm`.
- Equal-split backend:
  - splits the range evenly,
  - scans each chunk in parallel,
  - stops early when a lower result has already been found.
- Growing-block backend:
  - performs an initial sequential probe,
  - then dynamically claims increasingly large blocks via `__fetch_and_add`,
  - uses selector-provided sequential subsearch within each block.
- Constant-size backend:
  - performs the same initial sequential probe,
  - then assigns fixed-size blocks in round-robin order across threads.
- All backends return a pair of iterators aligned to the first match/mismatch position.

## Dependencies
- `<bits/stl_algobase.h>`
- `parallel/features.h`
- `parallel/parallel.h`
- `parallel/compatibility.h`
- `parallel/equally_split.h`

## Integration points
- Depends on selector types from `find_selectors.h` for both per-position predicate checks and block-local sequential fallback algorithms.
- Uses concurrency primitives from `compatibility.h` and tuning from `_Settings`.

## Risks
- Result publication relies on lock-protected updates plus OpenMP flushes; subtle ordering issues would affect early termination.
- Performance is highly sensitive to tuning parameters such as `find_sequential_search_size`, `find_scale_factor`, and block sizes.
- The constant-size and growing-block strategies both assume random-access iterators and equal-length companion ranges where applicable.

## Test/build signals
- Assertion-enabled builds validate the dispatcher default path.
- Runtime tests should cover all enabled backend macros from `features.h` because behavior changes materially by setting.
