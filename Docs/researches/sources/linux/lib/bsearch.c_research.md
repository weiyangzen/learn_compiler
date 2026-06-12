# Research: sources/linux/lib/bsearch.c

## Purpose
`bsearch.c` exposes the kernel's generic binary-search function as an exported symbol.

## Important APIs and Data Structures
- Exported API: `bsearch(const void *key, const void *base, size_t num, size_t size, cmp_func_t cmp)`.
- Comparator type: `cmp_func_t` from `linux/bsearch.h`.

## Control Flow
The function delegates directly to `__inline_bsearch()`, which performs the actual binary search over a sorted array. It is marked with `NOKPROBE_SYMBOL()` so kprobes do not instrument it.

## Dependencies
The file depends on `linux/bsearch.h`, export support, and kprobes annotation support.

## Integration Points
Any kernel subsystem with a sorted fixed-size array can call `bsearch()`. The exported symbol allows modular users.

## Risks
- Callers must provide an array sorted according to exactly the same comparator.
- Comparator bugs can cause missed matches or undefined search behavior.
- `num * size` arithmetic and pointer validity are caller responsibilities.

## Test/Build Signals
- Unit tests should cover empty arrays, single-element arrays, first/middle/last matches, absent keys, and custom key-vs-element comparators.
- Build should confirm `__inline_bsearch()` is available from the header.
