# Research: sources/gcc/libstdc++-v3/include/ext/rc_string_base.h

## Purpose
This internal header implements the reference-counted storage backend for GNU `vstring`-style strings. It packages length, capacity, refcount, and character storage into one allocation and supports copy-on-write style sharing.

## Important APIs/data structures
- `template<typename _CharT, typename _Traits, typename _Alloc> class __rc_string_base`
- Nested `_Rep` header with `_M_length`, `_M_capacity`, `_M_refcount`, `_M_refdata`, `_M_refcopy`, `_S_create`, `_M_destroy`, and `_M_clone`.
- Static `_S_empty_rep` sentinel for the shared empty string.
- Mutating methods: `_M_assign`, `_M_reserve`, `_M_mutate`, `_M_erase`, `_M_clear`, `_M_leak`, and `_M_set_length`.

## Control flow
Construction routes through `_S_construct` overloads that distinguish integer counts from iterators and further split input vs. forward iterators. Copy construction either bumps the refcount or clones if allocator/leak rules require it. Mutation checks sharing state: shared representations clone first, unique ones may modify in place. Disposal decrements the atomic refcount and destroys the representation only when the last owner releases it.

## Dependencies
It depends on `ext/atomicity.h`, `ext/alloc_traits.h`, and iterator utilities. It also assumes support from `__vstring_utility` for character copying, null checks, allocation hiders, and assign/move helpers.

## Integration points
The header is an internal storage layer used by `ext/vstring.h`. Its public-looking methods are really the contract expected by the higher-level string wrapper: allocate shared or unique buffers, expose data and size, and enforce copy-on-write semantics for non-const mutation.

## Risks
This is the most delicate string backend in the set. The refcount uses three states, including a leaked/nonsharable state `-1`, and correctness depends on consistent transitions between shared, unique, and leaked representations. Copy-on-write strings are historically subtle around threading, aliasing, and iterator invalidation. The allocation math in `_S_create` is also nontrivial and tied to amortized-growth heuristics.

## Test/build signals
Good signals include copy/share vs. clone behavior, mutation after copy, empty-string sentinel reuse, allocator-sensitive copy construction, exception safety in iterator constructors, and thread-visible refcount correctness. The specialized `_M_compare` fast path for `char` and `wchar_t` should also be covered because it short-circuits equality by representation identity.
