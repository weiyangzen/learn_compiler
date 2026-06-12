# Research: sources/gcc/libiberty/bsearch.c

## Purpose
This file provides a portable implementation of standard `bsearch`. It exists as a fallback for systems whose libc lacks the routine or where `libiberty` wants a known implementation for compatibility.

## Important APIs/data structures
- `bsearch(const void *key, const void *base0, size_t nmemb, size_t size, int (*compar)(const void *, const void *))` is the exported function.
- Local variables `base`, `lim`, `cmp`, and `p` drive the binary-search state.
- The comparison callback is assumed to implement ascending order and key-versus-element comparison.

## Control flow
The routine treats the array as a byte-addressed region and iteratively halves the remaining search span `lim`. At each step it computes the midpoint pointer `p`, compares `key` against that element, and either returns the match, moves right by advancing `base` past `p` and decrementing `lim`, or implicitly moves left by only halving `lim`. The loop ends when `lim` reaches zero, returning `NULL`.

## Dependencies
- Uses `config.h`, `ansidecl.h`, `<sys/types.h>`, and `<stdio.h>` for compatibility typedef availability.
- Depends entirely on the caller-supplied comparator for ordering logic.

## Integration points
- `Makefile.in` places `bsearch.o` in `CONFIGURED_OFILES`, while `bsearch_r.o` is required; together they provide both plain and re-entrant binary-search entry points.
- The function is suitable for any `libiberty` data structure code needing sorted-array lookup on platforms without a native implementation.

## Risks
- The implementation stores `nmemb` in `int lim`, which can truncate large arrays on platforms where `size_t` exceeds `int`.
- Correctness depends on the array already being sorted exactly as `compar` expects.
- There is no protection against comparator inconsistency or overflow in `(lim >> 1) * size`.

## Test/build signals
- `Makefile.in` defines an object rule for `bsearch.o` and includes it in `testlib.a`.
- The extensive in-file commentary about the halving logic is a signal that algorithmic compatibility was considered important enough to preserve explicitly.
