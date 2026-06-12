# Research: sources/llvm-project/flang-rt/lib/quadmath/modulo-real.cpp

## Purpose

`modulo-real.cpp` exports the REAL(16) `MODULO` intrinsic runtime entry.

## Important APIs/Data Structures

`ModuloReal16(F128Type x, F128Type p, const char *sourceFile, int sourceLine)` is exported and returns `RealMod<true>(x, p, sourceFile, sourceLine)`.

## Control Flow

The entry delegates to the shared numeric template, which applies MODULO-specific sign adjustment after the base remainder calculation and treats infinite divisor differently from `MOD`.

## Dependencies

It depends on `math-entries.h`, `numeric-template-specs.h`, `RealMod`, and `Terminator` source-location reporting.

## Integration Points

Lowered REAL(16) `MODULO` calls use this symbol in the quadmath runtime path.

## Risks

The boolean template argument is the only distinction from `MOD`; using the wrong one would alter sign and infinity behavior. Zero divisor and NaN handling come from the shared template.

## Test/Build Signals

Build signals are conditional symbol emission. Tests should cover sign-of-result rules, zero divisor diagnostics, infinities, NaNs, signed zero, and large-magnitude operands.
