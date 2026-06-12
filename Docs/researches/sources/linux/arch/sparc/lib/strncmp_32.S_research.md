# Research: sources/linux/arch/sparc/lib/strncmp_32.S

## Purpose
Implements a hand-optimized 32-bit SPARC `strncmp` that compares two strings up to `n` bytes and returns the first difference or zero.

## Important APIs/Data Structures
- Exported symbol: `strncmp`.
- Uses an unrolled four-byte comparison body plus a scalar tail path.
- Works directly on byte loads and integer subtracts rather than using wider vectorized compares.

## Control Flow
- For `n <= 3`, execution goes directly to the scalar tail.
- Otherwise the function computes a four-byte chunk count and enters an unrolled loop that repeatedly loads bytes from both strings, checks for NUL, compares, and either advances or returns the difference.
- After each four-byte group, it decrements the chunk counter and falls back to a residual-byte loop for the final `n % 4` bytes.
- The exit path returns `0` if all compared bytes match within the length bound.

## Dependencies
- Includes `<linux/export.h>` and `<linux/linkage.h>`.
- Relies on SPARC register calling conventions and predictable byte-load semantics.

## Integration Points
- Replaces generic `strncmp` with an architecture-specific routine on SPARC32.
- Exported symbol makes it available to modules and common kernel string paths.

## Risks
- The repeated local labels and unrolled structure are easy to mis-edit.
- NUL handling and the `n` decrement logic interact tightly; an off-by-one would change observable string API semantics.

## Test/Build Signals
- Exported as the canonical `strncmp`.
- Good validation requires cases with early NULs, equal prefixes, mismatches in unrolled positions, and short lengths 0 to 3.
