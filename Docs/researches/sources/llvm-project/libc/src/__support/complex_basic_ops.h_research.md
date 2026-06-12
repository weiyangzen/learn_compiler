# Research: sources/llvm-project/libc/src/__support/complex_basic_ops.h

## Purpose
Implements basic operations for C complex values by bit-casting them to a simple `{real, imag}` representation and back.

## Important APIs/Data Structures
- `conjugate<T>(T c)` negates the imaginary component and returns the same complex type.
- `project<T>(T c)` implements complex projection semantics for infinities, returning positive-infinite real and signed zero imaginary when either component is infinite.
- Both APIs are inline templates parameterized on concrete complex storage types.

## Control Flow
- The functions bit-cast `T` to `Complex<make_real_t<T>>`, mutate or inspect fields, then bit-cast back.
- `project` uses `fputil::FPBits` to detect infinity and construct positive infinity.

## Dependencies
- Depends on `complex_type.h`, libc `cpp::bit_cast`, and `FPUtil/FPBits.h`.
- Relies on the assumption that C complex object layout matches the local `Complex<T>` pair layout.

## Integration Points
- Used by libc complex math entry points that need portable helpers without C++ `std::complex`.
- Integrates with type-property macros for optional float16/float128 complex support through `complex_type.h`.

## Risks
- Any target where complex layout diverges from `{real, imag}` would break these bit-cast operations.
- Signed-zero handling in `project` is subtle and should be tested for both positive and negative imaginary infinities.

## Test/Build Signals
- Tests should cover float, double, long double, optional cfloat16/cfloat128, finite values, infinities, NaNs, and signed zero.
- Constexpr coverage depends on `LIBC_BIT_CAST_CONSTEXPR` availability.
