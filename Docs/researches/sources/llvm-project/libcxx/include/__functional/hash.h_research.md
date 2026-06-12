# Research: sources/llvm-project/libcxx/include/__functional/hash.h

## Purpose
This header implements the primary `std::hash` machinery for scalar, pointer, enum, floating-point, and `nullptr_t` types, plus libc++ internal memory hashing helpers.

## Important APIs/Data Structures
Important internals include `__loadword`, `_PairT`, `__murmur2_or_cityhash`, `__hash_memory`, `__scalar_hash`, and `__hash_combine`. Public specializations include `hash<T*>`, `hash<nullptr_t>`, and the primary `hash<T>` deriving from `__hash_impl<T>`. `__check_hash_requirements`, `__has_enabled_hash`, and `__enable_hash_helper` support SFINAE for hash-enabled types.

## Control Flow
Memory hashing uses Murmur2 on 32-bit `size_t` and CityHash64 on 64-bit `size_t`. Scalar hashing maps values fitting in `size_t` directly or hashes their object representation for larger scalars. Integral hashes return casts when possible; enum hashes delegate to the underlying type; floating hashes normalize positive and negative zero to the same result; `long double` zeroes architecture-specific padding where needed.

## Dependencies
It depends on pointer/null support, unary function typedefs, functional forward declarations, address utilities, construction/invocation traits, enum/integral/floating traits, underlying type, swap, `cstdint`, and `cstring`.

## Integration Points
`unordered_*` containers, Boyer-Moore skip tables, and any standard facility requiring `std::hash` depend on this header. Availability of out-of-line `__hash_memory` is controlled by libc++ ABI availability macros.

## Risks
Hash values are ABI and platform sensitive. CityHash implementation fixes are gated by ABI macros, and padding handling for `long double` is architecture-specific. Hashing object representations must avoid undefined behavior and preserve equal-values-equal-hash requirements.

## Test/Build Signals
Tests should cover all fundamental hash specializations, pointer and nullptr hashing, enum hashing, disabled hash detection, zero floating-point normalization, long double on relevant architectures, 32-bit and 64-bit platforms, and ABI macro variants.
