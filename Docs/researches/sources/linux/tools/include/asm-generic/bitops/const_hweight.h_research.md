# Research: sources/linux/tools/include/asm-generic/bitops/const_hweight.h

## Purpose
Provides compile-time and constant-aware population-count helpers for 8-, 16-, 32-, and 64-bit values in the generic tools bitops layer.

## Important APIs/data structures
`__const_hweight8/16/32/64`, public `hweight8/16/32/64`, strict constant forms `HWEIGHT8/16/32/64`, and type-erased `HWEIGHT`.

## Control flow
Small-width counts are composed upward: 8-bit tests each bit, 16-bit sums two 8-bit halves, 32-bit sums two 16-bit halves, and 64-bit sums two 32-bit halves. The public macros select constant folding when `__builtin_constant_p` is true, otherwise they call architecture hweight hooks.

## Dependencies
Requires `BUILD_BUG_ON_ZERO`, `u64`, and `__arch_hweight*` definitions from the surrounding bitops include chain.

## Integration points
Included by `asm-generic/bitops/hweight.h` and then exposed through `linux/bitops.h` for bitmap and hash helpers.

## Risks
Constant macros can evaluate expressions multiple times if misused, and `HWEIGHT*` intentionally fails compilation for non-constant inputs. Runtime fallback depends on the architecture hweight provider being available.

## Test/build signals
Build coverage comes from users that include `linux/bitops.h`; useful probes are compile-only checks for constant and non-constant hweight calls.
