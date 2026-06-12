# Research: sources/gcc/libstdc++-v3/include/ext/sso_string_base.h

## Purpose
This internal header implements the short-string-optimized backend for GNU `vstring`-style strings. It stores short payloads inline and allocates only when the string exceeds a local capacity.

## Important APIs/data structures
- `template<typename _CharT, typename _Traits, typename _Alloc> class __sso_string_base`
- Inline-storage layout: `_M_local_data[_S_local_capacity + 1]`, `_M_allocated_capacity`, `_M_string_length`, and allocator hider.
- Capacity and ownership helpers: `_M_is_local`, `_M_data`, `_M_capacity`, `_M_dispose`, and `_M_create`.
- Mutation API: `_M_assign`, `_M_reserve`, `_M_mutate`, `_M_erase`, `_M_swap`, and `_M_clear`.

## Control flow
Construction routes through `_M_construct` overloads selected by iterator category or count/value signatures. For input iterators it starts in local storage and grows on demand; for forward iterators it measures distance first and allocates once if needed. Mutation paths decide whether to stay local, grow to heap storage, or move from heap back to local storage during reserve/shrink scenarios. Swap contains several branches to handle local/local, local/heap, and heap/heap exchanges correctly.

## Dependencies
The file is hosted-only and relies on `__vstring_utility` and allocator traits from surrounding vstring infrastructure. It also uses iterator category dispatch, null-pointer checks, and libstdc++ exception helpers indirectly through that utility base.

## Integration points
Like `rc_string_base.h`, this is an internal storage policy used by `ext/vstring.h`. Higher-level string wrappers depend on it for allocator access, growth policy, null termination, and low-cost moves for small strings.

## Risks
The local-vs-heap dual representation makes swap, reserve, and move construction easy places for subtle bugs. `_M_compare` always returns `false`, so any caller expecting semantic comparison from this backend alone would be wrong; that function is clearly only a storage-policy hook. The fixed local capacity of 15 is also ABI-relevant.

## Test/build signals
Key signals are boundary tests around 15 characters, transitions between local and heap storage, move construction, reserve shrinking back to local storage, iterator-based construction, and exception safety during growth. Because null termination is maintained manually, tests should also check `data()` contents after every mutation path.
