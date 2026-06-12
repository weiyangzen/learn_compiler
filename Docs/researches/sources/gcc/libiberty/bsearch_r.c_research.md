# Research: sources/gcc/libiberty/bsearch_r.c

## Purpose
This file implements `bsearch_r`, a re-entrant binary-search variant that threads an extra caller-supplied context pointer through the comparison callback. It generalizes `bsearch` for callers that need stateful comparison without global variables.

## Important APIs/data structures
- `bsearch_r(const void *key, const void *base0, size_t nmemb, size_t size, int (*compar)(const void *, const void *, void *), void *arg)` is the exported routine.
- Like `bsearch.c`, local state is tracked with `base`, `lim`, `cmp`, and `p`.
- The extra `arg` is passed unchanged to every comparator invocation.

## Control flow
The algorithm is the same iterative binary search used in `bsearch.c`. The midpoint element is calculated from the current base and half-range, `compar(key, p, arg)` determines the direction, equal returns the matching element, greater-than moves the base to the right half and decrements `lim`, and less-than keeps the left half by only halving `lim`. Failure to find a match yields `NULL`.

## Dependencies
- Uses `config.h`, `ansidecl.h`, and standard type headers.
- Requires the caller to provide a comparator with the three-argument signature.

## Integration points
- `Makefile.in` includes `bsearch_r.o` in `REQUIRED_OFILES`, so unlike plain `bsearch`, this entry point is always present in `libiberty.a`.
- It is an obvious fit for stateful search helpers elsewhere in the GNU toolchain where passing comparison context is cleaner than using globals.

## Risks
- As in `bsearch.c`, `lim` is an `int`, so very large `size_t nmemb` values can truncate.
- There is no standardization across libc implementations for `bsearch_r` callback ordering, so callers must match `libiberty`’s specific signature.
- Comparator mistakes still break search correctness silently.

## Test/build signals
- `Makefile.in` treats `bsearch_r.o` as a required object and compiles regular, PIC, and `noasan` variants.
- Its promotion to `REQUIRED_OFILES` suggests downstream users rely on this exact API regardless of host libc support.
