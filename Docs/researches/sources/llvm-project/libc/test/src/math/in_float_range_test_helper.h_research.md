# Research: sources/llvm-project/libc/test/src/math/in_float_range_test_helper.h

## Purpose
`in_float_range_test_helper.h` defines a reusable `CHECK_DATA` macro for sampled float-range MPFR comparisons. It lets tests scan a bit-pattern interval, apply a predicate, and compare a function result against an MPFR operation.

## Important APIs/Data Structures
- `CHECK_DATA(start, stop, mfp_op, f, f_check, count, prec)` is the only public macro.
- `FPBits(start).uintval()` and `FPBits(uint32_t(v)).get_val()` convert between boundary values, sampled integer encodings, and `float` inputs.
- `f_check` filters values before `EXPECT_MPFR_MATCH_ALL_ROUNDING` is evaluated.

## Control Flow
- The macro computes unsigned start/stop encodings, iterates from `0` upward, interpolates a sampled bit pattern across the interval, stops after crossing `ustop`, and checks only values accepted by `f_check`.
- For accepted inputs it calls `f`, casts the result to `float`, and compares all rounding modes against the requested MPFR operation and precision.

## Dependencies
- Direct includes: `hdr/stdint_proxy.h`.
- The macro expects the including file to provide `FPBits` and `EXPECT_MPFR_MATCH_ALL_ROUNDING`.

## Integration Points
- Used by math tests that need a compact sampled range loop without writing the loop locally.
- The macro is header-only and expands into the including test fixture scope.

## Risks
- Macro arguments are evaluated inside generated code, so side effects in `f` or `f_check` arguments would be risky.
- The interpolation uses integer arithmetic over bit encodings and samples rather than exhaustively covering all float values.
- The macro assumes increasing bit encodings between `start` and `stop`; inverted ranges would not behave as a bidirectional scan.

## Test/Build Signals
- Build signal: any including test must supply the expected FPBits and MPFR assertion names.
- Runtime signal: sampled values that pass `f_check` match MPFR within `prec`.
- No test was run for this research item; observations are from static inspection of the listed source file only.
