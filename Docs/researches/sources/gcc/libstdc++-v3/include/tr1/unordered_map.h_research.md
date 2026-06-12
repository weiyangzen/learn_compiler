# Research: sources/gcc/libstdc++-v3/include/tr1/unordered_map.h

## Purpose
This internal TR1 header defines `unordered_map` and `unordered_multimap` as thin frontends over the generic `_Hashtable` implementation configured for `pair<const Key, T>` storage and key extraction from the pair’s first element.

## Important APIs/data structures
- Internal templates `__unordered_map` and `__unordered_multimap` expose the raw `_Hashtable` instantiations and accept an extra `__cache_hash_code` boolean.
- Public wrappers `unordered_map` and `unordered_multimap` inherit from the internal versions without the explicit cache parameter.
- Core configuration points:
  - extractor: `std::_Select1st<std::pair<const _Key, _Tp> >`
  - range hashing: `__detail::_Mod_range_hashing`
  - ranged-hash tag: `__detail::_Default_ranged_hash`
  - rehash policy: `__detail::_Prime_rehash_policy`
  - uniqueness flag: `true` for map, `false` for multimap
  - constant-iterator flag: `false`, allowing mutable mapped values
- Free `swap` overloads are provided for both internal and public types.

## Control flow
- Constructors just forward bucket hints, hash/equality functors, allocators, and optional ranges into the base `_Hashtable`.
- There is no new lookup or insertion logic here; all runtime behavior is delegated to `_Hashtable`.
- The unique/multi distinction is expressed entirely by the boolean template parameter passed to `_Hashtable`.

## Dependencies
- Depends on prior inclusion context supplying `_Hashtable`, `hash`, `std::_Select1st`, allocators, and TR1 support macros.
- Uses policy types from `tr1/hashtable_policy.h` indirectly through `_Hashtable`.

## Integration points
- `operator[]` is inherited from `_Map_base` through `_Hashtable` for unique-map instantiations.
- This header is the specialization layer that turns the generic hashtable machinery into map-shaped TR1 containers.

## Risks
- The file is structurally thin, so most risk lies in choosing the correct `_Hashtable` policy combination.
- API/ABI differences between internal `__unordered_*` and public `unordered_*` wrappers must remain aligned.

## Test/build signals
- Constructor forwarding and `swap` overloads are the main local surfaces to validate.
- Broader unordered-map tests effectively cover this header because nearly all behavior is inherited.
