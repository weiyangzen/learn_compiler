# Research: sources/gperf/src/positions.cc

## Purpose
`positions.cc` implements the mutating set operations and external rendering for `Positions`. It provides the concrete logic that maintains reverse-ordered key-position sets and enforces internal invariants with hard process exits on impossible states.

## Important APIs/data structures
- `Positions::contains(int pos) const`: reverse-order membership check with early exit.
- `Positions::add(int pos)`: inserts while keeping reverse order; rejects overflow and duplicates.
- `Positions::remove(int pos)`: deletes while preserving compact storage; rejects missing elements.
- `Positions::print() const`: renders the set as gperf CLI syntax, including comma-separated positions, ranges, `$`, or `*`.
- Non-optimized builds include remaining inline methods from `positions.icc` through `#include`.

## Control flow
- `contains` scans from the smallest stored position upward through reverse-ordered storage and breaks once values exceed the target.
- `add` disables `_useall`, checks capacity, then shifts elements until it finds the insertion point. Duplicate insertion is treated as an internal error and terminates the process.
- `remove` disables `_useall`, scans for the requested value while shifting elements to close the gap, and exits if the value is absent.
- `print` has two branches:
  - if `_useall`, emit `*`;
  - otherwise walk positions in ascending external order, collapse consecutive numeric runs into `a-b`, and append `$` if `LASTCHAR` was present.

## Dependencies
- `<stdio.h>` for diagnostics and printing.
- `<stdlib.h>` for `exit(1)`.
- `<string.h>` for non-inline support.
- `positions.icc` for constructors, sort logic, iterators, and simple accessors.

## Integration points
- Used by `options.cc` during CLI parsing to build and validate explicit `-k` selections.
- Used by `search.cc` when computing mandatory positions and optimizing the set by add/remove/replace operations.
- Used by `output.cc` through `print()` for generated comments and iterators from `positions.icc`.

## Risks
- Error handling uses `fprintf(stderr, ...)` plus `exit(1)`, which assumes these paths are unreachable internal errors rather than recoverable conditions.
- `add` and `remove` rely on the reverse-order invariant established elsewhere; misuse from raw `pointer()` writes can corrupt behavior.
- `print` mixes ordering/range compression with `$` handling; subtle formatting bugs would affect reproducibility and debugging, not just presentation.

## Test/build signals
- Good targeted tests:
  - `add`/`remove` preserve order.
  - duplicate insertion and missing removal fail as expected.
  - `print` collapses ranges correctly and places `$` last.
  - `_useall` suppresses explicit list printing.
- Build signal depends on `positions.icc` remaining compatible with both optimized and non-optimized inclusion styles.
