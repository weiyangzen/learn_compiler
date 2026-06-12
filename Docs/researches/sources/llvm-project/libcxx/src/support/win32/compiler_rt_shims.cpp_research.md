# Research: sources/llvm-project/libcxx/src/support/win32/compiler_rt_shims.cpp

## Purpose
Provides Windows replacements for compiler-rt complex arithmetic builtins that may be absent from the platform runtime.

## Important APIs/Data Structures
Exports `__muldc3`, `__mulsc3`, `__divdc3`, and `__divsc3` with C ABI. Internal templates `mul_impl<T>` and `div_impl<T>` return `std::__complex_t<T>`.

## Control Flow
Multiplication computes the naive complex result and recalculates when NaNs indicate infinity/overflow corner cases. Division rescales the divisor, computes the quotient, and handles zero denominator, infinite numerator, and infinite divisor cases.

## Dependencies
Uses `<cmath>` for classification and scaling and `<complex>` for libc++ complex representation.

## Integration Points
Satisfies builtin symbols expected by generated code when libc++ is built on Windows without compiler-rt support.

## Risks
IEEE behavior for NaN, infinity, signed zero, overflow, and `_Complex` ABI return layout must match compiler expectations.

## Test/Build Signals
Signals include Windows link tests and complex multiply/divide tests covering finite, zero, infinity, NaN, and overflow cases.
