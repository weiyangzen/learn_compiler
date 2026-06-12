# Research: sources/llvm-project/flang-rt/lib/quadmath/nearest.cpp

## Purpose

`nearest.cpp` exports the REAL(16) `NEAREST` intrinsic runtime entry.

## Important APIs/Data Structures

`Nearest16(F128Type x, bool positive)` returns `Nextafter<true>::invoke(x, +/-F128_RT_INFINITY)`.

## Control Flow

The direction flag selects positive or negative infinity as the target, then the backend `nextafter` operation computes the adjacent representable REAL(16) value.

## Dependencies

It depends on `math-entries.h`, backend `Nextafter`, and backend infinity macros.

## Integration Points

Lowered REAL(16) `NEAREST` calls link to this wrapper rather than relying on unavailable inline `nextafter` overloads.

## Risks

Backend `nextafter` determines behavior for NaNs, infinities, and signed zero. Correct infinity constants are required for the selected REAL(16) representation.

## Test/Build Signals

Build signals are symbol emission under 128-bit support. Tests should cover both directions, zero, finite boundaries, infinities, and NaNs.
