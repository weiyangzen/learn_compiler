# Research: sources/gcc/libstdc++-v3/testsuite/util/native_type/native_multimap.hpp

## Purpose
This wrapper adapts `std::multimap` for PBDS tests that treat a multimap entry as a full `(key, value)` object rather than key-only lookup.

## Important APIs/Data Structures
- `native_multimap<Key, Data, Less_Fn, _Alloc>`.
- Inherits from `std::multimap<Key, Data, Less_Fn, rebind<pair<const Key, Data>>::other>`.
- Exposes `container_category = native_tree_tag`, allocator/iterator typedefs, `const_reference`, and custom `insert`/`find` overloads on full pairs.

## Control Flow
- `insert` scans the equal-range for a key and suppresses duplicate `(key, value)` pairs.
- `find` scans the equal-range for a key and then matches the mapped value.
- `name()` and `desc()` identify the wrapper for reporting.

## Dependencies
- Includes `<map>`, `<string>`, PBDS type utilities, and `native_tree_tag`.

## Integration Points
- Supports generic multimap tests that expect pair-oriented operations across PBDS and native baselines.

## Risks
- Duplicate suppression makes semantics intentionally stricter than a raw `std::multimap`.
- Linear scans across equal ranges affect performance measurements.

## Test/Build Signals
- No direct tests.
- Indirectly validated by multimap comparison and performance harnesses.
