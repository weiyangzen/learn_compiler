# Research: sources/llvm-project/libcxx/test/libcxx-03/iterators/iterator.primitives/iterator.operations/prev.verify.cpp

## Purpose
This file negative compile-test for `std::prev`, ensuring non-bidirectional iterator usage is diagnosed. It belongs to the iterator internals and iterator adaptors portion of the requested subset.

Source intent cues:
- std::prev

## Important APIs/Data Structures
- standard API references: `std::prev`.
- local functions/helpers: `test`.

Observed includes:
- `iterator`
- `test_iterators.h`

## Control Flow
Runtime control enters `main`, then local helper functions such as `test` build representative values and rely on assertions/static assertions to pin the expected behavior.

## Dependencies
Included headers/local helpers: `iterator`, `test_iterators.h`.
No local lit feature directives are declared in the file.

## Integration Points
Integrates with the libc++ lit verify pipeline for iterator internals and iterator adaptors; it protects compile-time contracts and diagnostic guarantees.

## Risks
- the main risk is silent semantic drift if assertions do not cover all edge cases around this focused regression.

## Test/Build Signals
This is a verify test: success means compilation emits the expected diagnostics and no unexpected diagnostics. Assertion/static assertion count observed in the source: `0`.

Lit/source directives:
- No file-local lit directives.
