# Research: sources/llvm-project/flang-rt/lib/quadmath/complex-math.c

## Purpose

`complex-math.c` exports COMPLEX(16) math runtime entries by forwarding to backend-specific complex functions selected in `complex-math.h`.

## Important APIs/Data Structures

Entries include `CAbsF128`, `CAcosF128`, `CAcoshF128`, `CAsinF128`, `CAsinhF128`, `CAtanF128`, `CAtanhF128`, `CCosF128`, `CCoshF128`, `CExpF128`, `CLogF128`, `CPowF128`, `CSinF128`, `CSinhF128`, `CSqrtF128`, `CTanF128`, and `CTanhF128`.

## Control Flow

When `HAS_LDBL128 || HAS_FLOAT128`, each exported C function receives a `CFloat128ComplexType`, calls the corresponding `C...` macro, and returns either a real 128-bit absolute value or complex 128-bit result.

## Dependencies

It depends on `complex-math.h`, which maps macros to libquadmath complex functions or long-double C complex libm functions.

## Integration Points

Lowered complex REAL(16) intrinsic calls link against these entries through the quadmath runtime library or interface source path.

## Risks

The file is pure forwarding, so all branch cuts, NaN handling, infinities, and ABI representation come from the backend. C complex type compatibility with `CFloat128ComplexType` is critical.

## Test/Build Signals

Build signals are successful C compilation under selected backend macros. Tests should compare COMPLEX(16) trig, hyperbolic, exponential/log, power, sqrt, and absolute-value results against expected backend behavior.
