# Research: sources/gcc/libstdc++-v3/src/c++11/hash_c++0x.cc

## Purpose
This file defines the `std::hash<long double>` implementation used in C++11 builds. It provides a stable out-of-line hashing algorithm for extended-precision floating-point values.

## Important APIs/Data Structures
The single exported definition is `hash<long double>::operator()(long double) const noexcept`. It uses `__builtin_frexpl`, target macros such as `__SIZE_MAX__` and `__LDBL_MAX_EXP__`, and intermediate `size_t` values `__hibits` and `__coeff`.

## Control Flow
The algorithm first normalizes `0` and `-0` to hash as zero. For nonzero values it separates exponent and mantissa with `frexpl`, folds sign into the mantissa, scales by `SIZE_MAX + 1`, extracts high bits and remaining mantissa bits, and combines them with an exponent-derived coefficient.

## Dependencies
The file requires a C++11 build, includes `<type_traits>` and `<bits/functional_hash.h>`, and relies on compiler builtins for floating-point decomposition. There are no external runtime dependencies.

## Integration Points
This implementation is consumed by unordered containers and any other code using `std::hash<long double>`. It complements the primitive hash specializations defined elsewhere in libstdc++.

## Risks
Hash quality depends on floating-point format assumptions, especially on 32-bit targets or extended `long double` representations. Any platform-specific change to `long double` layout could affect distribution characteristics even if ABI remains intact.

## Test/Build Signals
Useful checks include equality-preserving properties such as `0` and `-0` hashing identically, plus stable behavior across representative nonzero values. The file refuses to compile outside a C++11-or-later mode.
