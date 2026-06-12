# Research: sources/linux/lib/sort.c

## Purpose
`sort.c` provides the kernel's generic non-recursive heapsort implementation. It offers comparator/swap APIs with and without private data, plus variants that either may or may not call `cond_resched()`.

## Important APIs/Data Structures
- Public APIs are `sort_r()`, `sort_r_nonatomic()`, `sort()`, and `sort_nonatomic()`.
- Comparator types are `cmp_r_func_t` and `cmp_func_t`; swap types are `swap_r_func_t` and `swap_func_t`.
- `struct wrapper` adapts old comparator/swap signatures to the `_r` implementation.
- Internal swap selectors use sentinel values for 64-bit word, 32-bit word, byte, and wrapper swaps.

## Control Flow
`__sort_r()` picks an efficient swap strategy based on element size and alignment unless the caller supplies one. It then performs heapsort using byte offsets instead of element indexes. The first phase builds the heap; the second repeatedly extracts large elements and sifts displaced elements down. `sort_r_nonatomic()` and `sort_nonatomic()` pass `may_schedule=true`, allowing rescheduling during long sorts.

## Dependencies
The file depends on `linux/sort.h`, export infrastructure, type definitions, alignment configuration, optional efficient unaligned access, and scheduler support for nonatomic variants.

## Integration Points
Any kernel subsystem can use these exports for in-place sorting of fixed-width arrays. The wrapper functions preserve compatibility with the older `sort()` callback style while centralizing implementation in `__sort_r()`.

## Risks
Comparator consistency is required; non-transitive comparators can produce undefined order. The implementation is not stable, so equal elements may be reordered. Custom swap functions must obey the exact element size and private-data contract. Very large `num * size` values could overflow `size_t` before sorting logic sees them, so callers should pass sane arrays.

## Test/Build Signals
Testing should include byte-sized and word-sized elements, aligned and unaligned bases, custom swaps, reverse-sorted input, duplicate keys, and nonatomic long-running sorts. The listed subset has no direct sort selftest.
