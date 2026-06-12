# Research: sources/llvm-project/libc/src/__support/fixed_point/fx_bits.h

## Purpose
Implements bit-level fixed-point utilities and arithmetic helpers for compilers with C fixed-point support.

## Important APIs/Data Structures
- `FXBits<T>` exposes fixed-point fraction, integral, sign, raw bits, exponent, setters, and value reconstruction.
- `bit_and`, `bit_or`, `bit_not`, `abs`, `round`, `countls`, `bitsfx`, `idiv`, and `divi` provide fixed-point operations.
- `nrstep` is the Newton-Raphson reciprocal refinement used by integer-to-fixed division.

## Control Flow
- All active code is guarded by `LIBC_COMPILER_HAS_FIXED_POINT`.
- `FXBits` constructors accept only the exact fixed-point type or exact storage type to avoid accidental promotion.
- `divi` has fast power-of-two handling, special `INT_MIN` scaling, Newton-Raphson approximation, and saturation on overflow.

## Dependencies
- Depends on stdfix macros, libc CPP algorithm/bit/limits/type_traits, `libc_assert.h`, null-check and optimization macros, math extras, and `fx_rep.h`.
- Uses fixed-point literal suffixes and compiler fixed-point operators.

## Integration Points
- Used by fixed-point libc functions that need portable bit access unavailable through native operators.
- Build integration is provided by `fixed_point/CMakeLists.txt` target `fx_bits`.

## Risks
- Division by zero and some overflow behavior is intentionally guarded or documented against fixed-point standard undefined behavior.
- The checkout shows duplicated `using Type = unsigned accum;` in `fx_rep.h`, which is adjacent metadata consumed here.
- Bit layout masks assume `FXRep<T>` accurately describes compiler fixed-point representation.

## Test/Build Signals
- Tests should be gated on compiler fixed-point support and cover signed/unsigned fract and accum variants.
- Important cases include min-value absolute saturation, rounding near max, count-leading-sign bits, divide-by-zero trap mode, and `divi` power-of-two and non-power-of-two denominators.
