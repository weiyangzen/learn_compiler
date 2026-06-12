# Research: sources/gcc/libquadmath/math/ldexpq.c

## Purpose
Implements `ldexpq` as a simple scaling wrapper around `scalbnq`, adding POSIX-style range error handling.

## Important APIs/Data Structures
- `__float128 ldexpq(__float128 value, int exp)`: exported scaling function.
- `finiteq` and `scalbnq`.
- `errno` with `ERANGE`.

## Control Flow
- Returns `value + value` unchanged for non-finite inputs and zero, preserving NaN/Inf behavior.
- Calls `scalbnq(value, exp)` for the actual exponent adjustment.
- If the scaled result is non-finite or zero, it sets `errno = ERANGE` before returning.

## Dependencies
- Includes `quadmath-imp.h`.
- Delegates the core exponent manipulation to `scalbnq`.

## Integration Points
- Serves as the public `ldexp`-style API while centralizing the actual scaling logic in `scalbnq`.
- Any caller expecting `errno` updates relies on this wrapper rather than calling `scalbnq` directly.

## Risks
- The implementation is intentionally thin; changing it to duplicate `scalbnq` logic would create semantic drift.
- Range handling is based on the post-scaled value being zero or non-finite, so platform-specific underflow details matter.

## Test/Build Signals
- Source comments note that versioning is handled elsewhere, implying this file is a straightforward semantic adapter.
- Tests should check normal scaling, overflow, underflow, zeros, infinities, and NaNs.
