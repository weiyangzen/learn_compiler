# Research: sources/linux/drivers/gpu/drm/amd/display/include/fixed31_32.h

## Purpose
Defines DAL/DC fixed-point arithmetic for 1 sign bit, 31 integer bits, and 32 fractional bits. Display color, scaler, timing, and gamma code use this type where floating point is unavailable or undesirable in kernel code.

## Important APIs/data structures
The central type is `struct fixed31_32 { long long value; }`, with constants for zero, epsilon, half, and one. Inline helpers cover construction, negation, comparison, clamp, shifts, add/subtract, integer multiply/divide wrappers, rounding, truncation, and hardware-format conversion declarations. Non-inline declarations provide fraction creation, multiply, reciprocal, trig, exp/log/pow support, and u/s fixed-format conversions.

## Control flow
Most operations are expression-style inline wrappers around the raw fixed-point value. `dc_fixpt_pow()` composes `log`, multiply, and `exp`, with explicit zero handling. Rounding helpers convert absolute raw values and restore sign after shifting. Conversion helpers are declared for implementation elsewhere.

## Dependencies
Relies on standard integer types, `bool`, and project assertion macros such as `ASSERT`. It defines fallback `LLONG_MIN`/`LLONG_MAX` when unavailable.

## Integration points
Used heavily by color gamma generation, transfer functions, scaler programming, and any path needing deterministic real-number math in DC. Hardware conversion functions feed register formats such as `u0d19`, `u2d19`, and `s4d19`.

## Risks
Overflow behavior is assertion-based, not recoverable. Some transcendental functions document limited valid ranges; callers must normalize inputs. Duplicate fallback definitions for `LLONG_MIN`/`LLONG_MAX` are harmless behind guards but easy to misread.

## Test/build signals
Build success depends on consumers including the needed DC/KCL types before this header. Runtime validation should exercise boundary values, negative rounding, clamp behavior, and gamma/color paths that use `pow`, `log`, and hardware-format conversions.
