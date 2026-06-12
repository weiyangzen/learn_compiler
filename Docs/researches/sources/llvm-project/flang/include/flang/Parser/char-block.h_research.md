# Research: sources/llvm-project/flang/include/flang/Parser/char-block.h

## Purpose
`char-block.h` defines `Fortran::parser::CharBlock`, a non-owning view over a contiguous block of characters used by the parser.

## Important APIs/data structures
`CharBlock` wraps `common::Interval<const char *>` and exposes constructors from pointers and strings, `empty`, `size`, iterators, indexing, `front`, `back`, containment/extension, blank scanning helpers, `ToString`, `NULTerminatedToString`, comparisons with other blocks and C strings, and streaming via `operator<<`. It also defines `CharBlockPointerComparator` and a `std::hash<CharBlock>` specialization.

## Control flow
The class provides lightweight view operations. Comparisons use `memcmp` or `strncmp` while guarding against null pointers when size is zero. Blank helpers scan the view linearly. `ExtendToCover` expands the underlying interval to include another block.

## Dependencies
It depends on Flang common intervals, standard algorithms, C string routines, string utilities, and LLVM raw output streams.

## Integration points
Parser tokens, source ranges, diagnostics, and maps keyed by source slices can use `CharBlock` without copying text.

## Risks
The class does not own storage, so users must ensure referenced character buffers outlive the view. Pointer-based comparison is explicitly marked for careful use because it orders by storage position, not textual contents.

## Test/build signals
Tests should cover empty/null comparisons, string conversion with embedded NULs, blank counting, containment/extension, hashing, and lexical comparisons against blocks and C strings.
