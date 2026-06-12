# Research: sources/gcc/libstdc++-v3/testsuite/util/native_type/native_hash_multimap.hpp

## Purpose
This wrapper adapts `std::tr1::unordered_multimap` to PBDS multimap-style tests, adding duplicate-suppression semantics for identical key/value pairs and a value-aware `find`.

## Important APIs/Data Structures
- `native_hash_multimap<Key, Data, Init_Size, Hash_Fn, Eq_Fn, Less_Fn, _Alloc>`.
- Inherits from `std::tr1::unordered_multimap<Key, Data, Hash_Fn, Eq_Fn, _Alloc>`.
- Exposes `container_category = native_hash_tag`, iterator typedefs, and `const_reference`.
- Custom methods: `insert(const_reference)`, `find(const_reference)`, and `find(const_reference) const`.

## Control Flow
- `insert` scans the equal-range for the key and suppresses insertion if the same mapped value is already present.
- `find` scans the equal-range for a key and returns the iterator whose `second` matches the requested value.
- Static `name()` and `desc()` identify the adapter as a native hash multimap baseline.

## Dependencies
- Includes `<tr1/unordered_map>`, PBDS utilities, `native_hash_tag`, and `<io/xml.hpp>`.

## Integration Points
- Supports PBDS multimap performance tests that expect multimap operations keyed on full `(key, value)` pairs rather than just keys.

## Risks
- Duplicate suppression means it does not behave like a raw `unordered_multimap`; it behaves more like a multimap with unique pairs.
- Linear scanning within equal ranges can distort performance relative to the underlying container.

## Test/Build Signals
- No standalone test body.
- Behavior is validated indirectly by multimap performance and comparison tests.
