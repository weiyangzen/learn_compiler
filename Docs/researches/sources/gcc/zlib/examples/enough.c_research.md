# Research: sources/gcc/zlib/examples/enough.c

## Purpose
`enough.c` is an analysis tool, not a compressor/decompressor utility. It enumerates valid complete prefix-code configurations and computes the maximum number of inflate table entries required for zlib's two-level Huffman decoder under a given symbol count, root table width, and maximum code length.

## Important APIs/Data Structures
- Core scalar types:
  - `big_t` for counting code families.
  - `code_t` for reasoning about remaining bit patterns.
- `struct tab`: variable-size bit-vector storage used for visited-state pruning.
- `string_t`: simple growable string accumulator used to print maximum-table subcodes.
- Global state bundle `g` contains configuration (`max`, `root`), work arrays (`code`, `num`, `done`), maximum table usage, and output text.
- Core functions:
  - `map()` converts `(syms, left, len)` into a dense array index.
  - `count()` memoizes the number of valid prefix-code continuations from a partial state.
  - `been_here()` tracks visited `(syms, left, len, mem, rem)` states for pruning.
  - `examine()` recursively evaluates inflate table memory usage for each reachable code family.
  - `enough()` drives the table-size search from `root + 1` bit subcodes.

## Control Flow
- `main()` parses optional arguments with defaults matching deflate literal/length codes (`286`, `9`, `15`), validates representability in internal integer types, allocates memoization structures, and counts valid codes for all symbol totals from `2` through `syms`.
- After counting, `main()` allocates the visited-state table and calls `enough()` unless the chosen root is too small to model the minimum code lengths it needs.
- `count()` recursively assigns how many codes use the current bit length, constrained by prefix-code completeness and maximum-length feasibility; it memoizes results in `g.num`.
- `enough()` walks only reachable states from the memoized table and calls `examine()` to compute decoder-table memory use.
- `examine()` models how zlib's inflate implementation grows sub-tables, updates the running maximum `g.large`, and appends any matching maximal subcode description to `g.out`.

## Dependencies
- Standard C headers only: `stdio.h`, `stdlib.h`, `string.h`, `stdarg.h`, `stdint.h`, `assert.h`.
- No direct dependency on zlib code at compile time; it models inflate behavior algorithmically.

## Integration Points
- Conceptually tied to zlib's inflate table construction rules and default roots (`9` for literal/length, `6` for distance), as described in the file comments.
- Useful for validating or explaining table-size constants and decoder memory assumptions in the inflate implementation.

## Risks
- The search relies on integer-range assumptions; large inputs can overflow `big_t` or `code_t`, and the program aborts or rejects such cases.
- The pruning and index mapping are compact but intricate. Any changes to state encoding would require careful revalidation.
- It intentionally does not handle cases where inflate would increase `root` because minimum code lengths exceed the requested root.

## Test/Build Signals
- Builds as a standalone analysis program with no zlib linkage requirement beyond conceptual alignment.
- Its output is a validation signal for decoder-memory reasoning; mismatches after inflate changes could indicate either a modeling drift here or a real contract change in the decoder.
