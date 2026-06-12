# Research: sources/gcc/libstdc++-v3/include/tr1/unordered_set.h

## Purpose
This internal TR1 header defines `unordered_set` and `unordered_multiset` as `_Hashtable` specializations where the stored value is also the key.

## Important APIs/data structures
- Internal templates `__unordered_set` and `__unordered_multiset` with optional `__cache_hash_code`.
- Public wrappers `unordered_set` and `unordered_multiset`.
- Core `_Hashtable` configuration:
  - key/value extractor: `std::_Identity<_Value>`
  - range hashing: `__detail::_Mod_range_hashing`
  - ranged-hash tag: `__detail::_Default_ranged_hash`
  - rehash policy: `__detail::_Prime_rehash_policy`
  - constant-iterator flag: `true`, matching set semantics
  - uniqueness flag: `true` for set, `false` for multiset
- Free `swap` overloads for internal and public types.

## Control flow
- Constructors only forward arguments to the selected `_Hashtable` base.
- Runtime semantics such as lookup, insertion, erase, and rehash are fully inherited from `_Hashtable`.
- The set versus multiset distinction is encoded by the final boolean template argument.

## Dependencies
- Depends on `_Hashtable`, `hash`, `std::_Identity`, allocator support, and the hashtable policy types used by `_Hashtable`.

## Integration points
- This header is the specialization layer that binds generic hashtable machinery to set-style TR1 containers.
- Constant iterators come from the selected `_Hashtable` configuration, not from logic written locally here.

## Risks
- Correctness depends on the policy tuple accurately reflecting set semantics, especially constant iterators and key identity extraction.
- Any divergence between internal and public wrapper defaults would create confusing API differences.

## Test/build signals
- Local behavior is mostly constructor and `swap` forwarding, so unordered-set functional tests are the real validation path.
