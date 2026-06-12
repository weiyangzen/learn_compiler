# Research: sources/linux/fs/xfs/scrub/xfarray.h

## Purpose
This header defines the xfile-backed fixed-record array interface used by online scrub and repair. It exposes array indexing, storage operations, sparse iteration helpers, and sort state definitions.

## Important APIs/data structures
`xfarray_idx_t` is the record index type, with `XFARRAY_NULLIDX` and `XFARRAY_CURSOR_INIT` sentinel/init values. `struct xfarray` stores the backing `xfile`, current length, max length, unset-slot count, object size, and optional object-size log2. Inline helpers include `foreach_xfarray_idx`, `xfarray_load_sparse`, `xfarray_append`, and `xfarray_iter`. Sorting uses `xfarray_cmp_fn`, constants `XFARRAY_ISORT_SHIFT`, `XFARRAY_ISORT_NR`, `XFARRAY_QSORT_PIVOT_NR`, `struct xfarray_sortinfo`, and `XFARRAY_SORT_KILLABLE`.

## Control flow
Callers create an array with an object size and optional capacity, store or append nonzero records, unset records to create sparse zero slots, and iterate either by raw index or by `xfarray_iter` over non-null data. `xfarray_sort` sorts all active records using the comparator and optional flags.

## Dependencies
The header depends on `struct xfile`, kernel comparator type `cmp_func_t`, folio declarations, `struct xchk_relax` from `scrub.h`, and common memory/string helpers used by inline functions.

## Integration points
`xfarray.c` implements the declared operations. Scrub collectors can include this header to keep large record collections outside pinned heap memory. `trace.h` references `struct xfarray` and `struct xfarray_sortinfo` for diagnostics.

## Risks
Because zeroed records mean unset, APIs assert against storing all-zero elements; callers needing zero-valued data need an encoded nonzero representation. The sortinfo layout stores variable scratch areas immediately after the struct and is documented in comments, so changes to constants or fields must preserve alignment and pointer arithmetic in `xfarray.c`.

## Test/build signals
Build signals include correct inlining with users that only see the header. Runtime signals are successful sparse loads that zero missing records, `xfarray_iter` returning 1/0/negative as documented, and sort operation respecting the comparator without leaking folio references.
