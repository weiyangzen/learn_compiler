# Research: sources/linux/tools/include/asm-generic/bitops/fls.h

## Purpose
Defines generic `fls()` behavior for finding the one-based position of the most significant set bit in an unsigned int.

## Important APIs/data structures
`generic_fls(unsigned int x)` and the fallback macro `fls(x)` when `__HAVE_ARCH_FLS` is not set.

## Control flow
Returns zero for input zero. For nonzero input it starts at 32 and shifts left by 16, 8, 4, 2, and 1 while decrementing the result until the top bit is reached.

## Dependencies
Uses compiler attributes `__always_inline` and `__attribute_const__` supplied by the tools compiler headers.

## Integration points
Consumed by `fls64.h`, `linux/log2.h`, and generic bit operations when an architecture does not override `fls`.

## Risks
The function is intentionally 32-bit; passing wider values through the macro truncates to unsigned int semantics. Zero is a special case and must not be treated as bit position 1.

## Test/build signals
Compile users of `ilog2`, `roundup_pow_of_two`, and `fls` on non-arch fallback builds; expected spot checks include `fls(0)==0`, `fls(1)==1`, and top-bit inputs.
