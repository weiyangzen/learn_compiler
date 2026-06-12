# Research: sources/linux/arch/powerpc/lib/div64.S

## Purpose
This file implements `__div64_32`, the 32-bit PowerPC helper for dividing a 64-bit unsigned dividend by a 32-bit unsigned divisor when the architecture lacks a more direct helper.

## Important APIs/Data Structures
The only API is `_GLOBAL(__div64_32)`. The caller passes a pointer to the 64-bit dividend in `r3` and the divisor in `r4`; the routine overwrites the pointed-to value with the quotient and returns the remainder in `r3`.

## Control Flow
The function first checks whether the high 32 bits of the dividend are already large enough for a simple high-word divide. If not, it repeatedly normalizes the high word by shifting both dividend estimate and divisor, computes a quotient estimate with `divwu`, multiplies back, subtracts, and accumulates the quotient until the high word becomes zero. It then finishes with a final 32-bit divide on the low word, stores the two-word quotient, and returns the remainder.

## Dependencies
It depends on the PowerPC integer divide/multiply instructions and generic register conventions from `asm/ppc_asm.h`.

## Integration Points
The makefile includes it only for `CONFIG_PPC32`. It fills the role of an architecture helper that higher-level 64/32 division macros can call.

## Risks
The comment documents an assumption that the top 32 bits of the dividend are initially non-zero. The routine mutates the input buffer in place, so callers must respect that contract.

## Test/Build Signals
There is no local selftest. The primary build signal is explicit makefile gating to `CONFIG_PPC32`, which indicates the routine exists to satisfy a narrow architecture need.
