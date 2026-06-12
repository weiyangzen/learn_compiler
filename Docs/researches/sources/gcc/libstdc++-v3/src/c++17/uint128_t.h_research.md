# Research: sources/gcc/libstdc++-v3/src/c++17/uint128_t.h

## Purpose
Defines a minimal fallback `uint128_t` type used by libstdc++ floating `to_chars` code on targets without native `__int128`.

## Important APIs/Data Structures
- `struct uint128_t` with endian-aware `lo`/`hi` layout.
- Conversions: default constructor, `uint64_t` constructor, explicit integral casts, `operator bool`.
- Arithmetic and bitwise operators: `&`, `|`, shifts, `+`, `-`, `*`, `/`, `%`, increment/decrement, compound assignments.
- Utility helpers: `umul64_64_128`, comparison operators, `__bit_width`, `__countr_zero`.

## Control Flow
The type keeps operations deliberately narrow. Multiplication is implemented as limb arithmetic around `umul64_64_128`. Division and modulus intentionally support only the cases Ryu needs (`2`, `5`, and `10`) and derive results from residue properties of `2^64` modulo `5`. Shift operators branch on whether the shift crosses the 64-bit limb boundary.

## Dependencies
- Uses `std::enable_if_t`, `std::is_integral_v`, `std::__bit_width`, and `std::__countr_zero` from the including context.
- Uses `__glibcxx_assert` and GCC builtins for overflow-aware addition/subtraction.

## Integration Points
This type exists specifically to support the Ryu generic and double conversion code when native 128-bit integer support is unavailable. It is not a general-purpose big integer abstraction.

## Risks
- Division and modulus are intentionally partial implementations; using unsupported divisors is assertion-fatal.
- Performance may lag native `__int128`, especially in code paths that repeatedly divide by `5` or `10`.
- Endianness-sensitive field layout means any external serialization assumptions would be unsafe.

## Test/Build Signals
- The file is guarded by assertions for shift ranges and supported divisors.
- Its comments clearly bind the implementation scope to floating-point `to_chars`, which is the main test surface that should exercise it.
