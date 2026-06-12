# Research: sources/gcc/libstdc++-v3/include/tr1/functional_hash.h

## Purpose
This header implements `std::tr1::hash` support for TR1 functional utilities. It defines the primary template, pointer specialization, trivial integer specializations, and FNV-based hashing support for floating-point and string-like specializations.

## Important APIs/data structures
- Primary template `std::tr1::hash<_Tp>` deriving from `std::unary_function`.
- Pointer specialization `hash<_Tp*>` hashing addresses by `reinterpret_cast<size_t>`.
- Macro `_TR1_hashtable_define_trivial_hash` generating integer-type specializations.
- FNV helper types `_Fnv_hash_base<4>`, `_Fnv_hash_base<8>`, and `_Fnv_hash`.
- Declared specializations for `long double`, `string`, `const string&`, and wide-string variants.

## Control flow
- Integral specializations are trivial casts to `size_t`.
- FNV helper implementations iterate byte-wise over object representations; the 4-byte and 8-byte size_t specializations use standard FNV-1a constants, while the generic fallback uses a simpler multiplicative hash.
- `float` and `double` specializations special-case signed zero so `0` and `-0` hash identically, then otherwise delegate to `_Fnv_hash`.

## Dependencies
- Resides in `namespace std::tr1` and uses libstdc++ visibility/versioning macros.
- Depends on deprecated `std::unary_function`, with local diagnostic suppression around those uses.
- Uses `size_t`, `string`, `wstring`, `reinterpret_cast`, and compiler-specific diagnostic pragmas.

## Integration points
- Intended to be included by higher TR1 functional headers rather than used directly, as the file comment states.
- Supplies hashing support for TR1 unordered-container style infrastructure and any code relying on `std::tr1::hash`.
- Integrates specializations for standard string types, but only declares some bodies, implying out-of-line definitions elsewhere.

## Risks
- The interface depends on deprecated base classes and legacy TR1 naming, so modernization pressure is high.
- Hashing raw object bytes for floating-point and potentially other types ties behavior to representation details and historical compatibility constraints.
- Some specializations are only declared here, so ABI or ODR problems could surface if corresponding definitions drift elsewhere.

## Test/build signals
- This header has real algorithmic content and should be tested beyond inclusion.
- Important edge cases include pointer hashing, `0.0` versus `-0.0`, integer specializations, and FNV behavior on 32-bit versus 64-bit `size_t`.
- Diagnostic pragmas around deprecated declarations and `long long` use signal sensitivity to warning-clean builds on modern compilers.
