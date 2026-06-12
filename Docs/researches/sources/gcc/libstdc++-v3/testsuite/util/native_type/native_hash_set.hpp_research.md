# Research: sources/gcc/libstdc++-v3/testsuite/util/native_type/native_hash_set.hpp

## Purpose
This adapter wraps TR1 unordered sets for PBDS comparison tests and adds an `erase_if` convenience method used by generic harnesses.

## Important APIs/Data Structures
- `native_hash_set<Key, Init_Size, Hash_Fn, Eq_Fn, Less_Fn, _Alloc, Cache_Hash>`.
- Inherits from `std::tr1::__unordered_set<...>`.
- Exposes `container_category = native_hash_tag`.
- Adds `erase_if(Pred)` and metadata methods `name()` / `desc()`.

## Control Flow
- `erase_if` repeatedly scans the container, erases the first matching element it finds, restarts the scan, and counts removals.
- Constructors forward to the base set.
- `name()` and `desc()` mirror the cache-hash distinction used by `native_hash_map`.

## Dependencies
- Includes PBDS utilities, `native_hash_tag`, `<io/xml.hpp>`, and `<tr1/unordered_set>`.

## Integration Points
- Serves as a native hash-set baseline in associative comparisons.
- The added `erase_if` aligns the wrapper with APIs expected by PBDS-oriented generic tests.

## Risks
- `erase_if` is intentionally inefficient because it restarts scanning after each erase.
- Like the map wrapper, it depends on TR1 implementation details and carries an unused `Less_Fn` parameter.

## Test/Build Signals
- No direct tests.
- Coverage comes from generic PBDS tests that instantiate and operate on the wrapper.
