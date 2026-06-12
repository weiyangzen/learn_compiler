# Research: sources/gcc/libstdc++-v3/include/bits/functional_hash.h

## Purpose
`functional_hash.h` defines the core `std::hash` framework used by `<functional>` and the unordered containers. It supplies the primary template behavior, built-in specializations, byte-based hash backends, and the internal trait that tells hashtables whether a given hash function is “fast” enough to skip cached hash codes.

## Important APIs/Data Structures
- `template<typename _Result, typename _Arg> struct __hash_base`: legacy base carrying deprecated `result_type` and `argument_type`.
- Primary `template<typename _Tp> struct hash`: enabled for enums via `__hash_enum`, disabled for unsupported types via `__hash_not_enabled`.
- Explicit specializations for pointer types, integral types, floating-point types, and `nullptr_t`.
- `constexpr bool __is_hash_enabled_for<_Tp>`: detection trait checking whether `hash<T>()(declval<T>())` is well-formed.
- `_Hash_impl` and `_Fnv_hash_impl`: internal byte-oriented hash engines with `hash` and `__hash_combine` helpers.
- `template<typename _Hash> struct __is_fast_hash`: ABI-relevant performance trait used by unordered containers.

## Control Flow
- Most hash specializations are intentionally trivial: integers cast to `size_t`, pointers reinterpret their address, enums hash through their underlying type, and `nullptr_t` hashes to zero.
- Floating-point specializations add a key normalization rule: `0` and `-0` both hash to zero, otherwise they delegate to `_Hash_impl::hash`.
- `_Hash_impl` and `_Fnv_hash_impl` route object hashing through lower-level byte hashing functions from `bits/hash_bytes.h`, optionally seeding or combining prior hash values.
- The primary `hash<T>` template does compile-time dispatch only: enum types inherit a working hasher, everything else inherits a deleted-base placeholder unless there is an explicit specialization elsewhere.

## Dependencies
- Includes `<type_traits>` and `<bits/hash_bytes.h>`.
- Uses libstdc++ traits such as `__void_t`, `__conditional_t`, and `__is_enum`.
- Consumed directly by `hashtable.h` and other unordered-container infrastructure.

## Integration Points
- `_Hashtable` in `bits/hashtable.h` uses `std::hash` specializations and the `__is_fast_hash` trait to decide whether to cache hash codes in nodes.
- `__hash_combine` helpers support construction of compound hashes in other library components.
- The enablement/disablement pattern shapes user experience: unsupported `hash<T>` instantiations fail by design unless the user provides a specialization.

## Risks
- `__is_fast_hash` affects unordered-container ABI because hash-code caching changes node layout and behavior; specialization mistakes can produce ODR or binary-compatibility issues.
- Raw byte hashing of arbitrary objects is only safe for types where representation-based hashing is intended; explicit specializations are required to avoid semantic bugs.
- The integral macro block is broad and ABI-sensitive, especially around extended integer types like `__int128`.
- Floating-point hashing must stay consistent with equality semantics, particularly around signed zero.

## Test/Build Signals
- C++17 adds the `nullptr_t` specialization; earlier modes omit it.
- The file explicitly documents the ABI impact of `__is_fast_hash`, signaling that build compatibility matters as much as correctness.
- `hash<long double>` is declared but not inline-defined here and is also marked as not fast, which is a useful signal for tests around container caching and linkage.
