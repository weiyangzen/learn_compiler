# Research: sources/gcc/libstdc++-v3/testsuite/util/native_type/native_hash_map.hpp

## Purpose
This adapter wraps TR1 unordered maps in the metadata shape expected by PBDS comparison tests.

## Important APIs/Data Structures
- `native_hash_map<Key, Data, Init_Size, Hash_Fn, Eq_Fn, Less_Fn, _Alloc, Cache_Hash>`.
- Inherits from `std::tr1::__unordered_map<...>`.
- Exposes `container_category = native_hash_tag`.
- Static metadata functions `name()` and `desc()` encode whether hash codes are cached.

## Control Flow
- Constructors forward either the initial bucket count or an iterator range to the base container.
- `name()` returns `"n_hash_map_cah"` or `"n_hash_map_ncah"`.
- `desc()` emits XML describing the wrapped container type and cache-hash setting.

## Dependencies
- Includes PBDS type utilities and standard policies, `native_hash_tag`, `<io/xml.hpp>`, and `<tr1/unordered_map>`.

## Integration Points
- Used by associative `string_form` and PBDS performance comparisons against native hash maps.

## Risks
- It depends on TR1 internals (`__unordered_map`), which are implementation-specific.
- The template parameter `Less_Fn` is unused and exists only for API symmetry with other wrappers.

## Test/Build Signals
- No standalone tests.
- Correctness is validated by successful use in generic PBDS test harnesses and expected report labels.
