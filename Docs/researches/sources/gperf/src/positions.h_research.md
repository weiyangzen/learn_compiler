# Research: sources/gperf/src/positions.h

## Purpose
`positions.h` defines the compact in-memory representation of selected keyword byte positions and the iterators used to traverse them in either descending or ascending order. These positions drive both search-time tuple selection and output-time hash expression generation.

## Important APIs/data structures
- `class Positions`
  - constants:
    - `LASTCHAR = -1`
    - `MAX_KEY_POS = 255`
    - `MAX_SIZE = MAX_KEY_POS + 1`
  - constructors for empty, one-position, and two-position sets.
  - `is_useall()`, `set_useall(bool)`: special handling for `*`.
  - `operator[](unsigned int)`, `pointer()`, `get_size()`, `set_size(...)`: direct storage access.
  - `sort()`: reverse-sort plus duplicate detection.
  - `contains`, `add`, `remove`: set operations assuming reverse order.
  - `iterator(...)` and `reviterator(...)`: directional traversal, optionally filtered by `maxlen`.
  - `print()`: external syntax renderer for comments/debugging.
- `class PositionIterator`
  - `next()`
  - `remaining()`
  - `EOS = -2`
- `class PositionReverseIterator`
  - same iteration contract in reverse direction.
- Internal storage:
  - `_useall`
  - `_size`
  - `_positions[MAX_SIZE]`

## Control flow
This header establishes the invariants used by the implementation:
- normal position sets are stored in reverse order,
- `LASTCHAR` represents the end-of-word pseudo-position,
- iterators hide order- and length-filtering logic from callers.

Callers typically fill the raw array through `pointer()` and `set_size()`, then call `sort()` once. After that, search/output code relies on iterators rather than direct array manipulation.

## Dependencies
- No project headers beyond optional `positions.icc`.
- Includes `<string.h>` only in the optimized inline path.
- Pulls inline method definitions from `positions.icc` when `__OPTIMIZE__` is enabled.

## Integration points
- `options.cc` parses `-k` into a `Positions` object.
- `search.cc` uses `Positions` to evaluate distinguishing tuples, alpha increments, and selected character multisets.
- `output.cc` walks the finalized positions to emit hash code.

## Risks
- The class exposes writable raw storage through `pointer()`, so callers can violate invariants unless they sort and size correctly afterward.
- `MAX_KEY_POS` must continue fitting the `_positions[]` element type; the comment documents this as a hard constraint.
- Semantics of `LASTCHAR` and `useall` are special cases layered on top of the same container, increasing the chance of misuse.

## Test/build signals
- The header implies tests for:
  - duplicate detection in `sort()`,
  - iterator filtering by `maxlen`,
  - correct `LASTCHAR` ordering and printing,
  - transitions between `useall` and explicit position storage.
- Build signal includes successful compilation in both inline (`__OPTIMIZE__`) and non-inline paths.
