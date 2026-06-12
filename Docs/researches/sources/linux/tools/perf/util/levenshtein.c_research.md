# Research: sources/linux/tools/perf/util/levenshtein.c

## Purpose
Implements a bounded Levenshtein edit-distance helper used for fuzzy matching or suggestion ranking.

## Important APIs/Data Structures
Exports `levenshtein(const char *string1, const char *string2, int swap_penalty, int substition_penalty, int insertion_penalty, int deletion_penalty)`. Internal macros compute minimum costs and index a dynamic-programming row buffer.

## Control Flow
The function allocates a `(len1 + 1) * (len2 + 1)` integer matrix, initializes first row/column from insertion/deletion penalties, then fills each cell from deletion, insertion, substitution, and adjacent-character swap costs. It returns the final distance and frees the matrix.

## Dependencies
Depends on libc `strlen`, `calloc`, and `free`; no perf-specific dependencies in the C file beyond the matching header.

## Integration Points
Available as a generic utility for command-line suggestions, symbol/event name matching, or other approximate string comparisons in perf.

## Risks
The full matrix is O(n*m) memory and can be expensive for long strings. Allocation failure returns 0, which is indistinguishable from identical strings and can bias callers. The public parameter name has a typo (`substition_penalty`) that must remain ABI-compatible with declarations.

## Test/Build Signals
Build signal is simple utility compilation. Tests should cover identical strings, insert/delete/substitute/swap costs, empty strings, asymmetric penalties, and allocation-failure behavior if callers depend on it.
