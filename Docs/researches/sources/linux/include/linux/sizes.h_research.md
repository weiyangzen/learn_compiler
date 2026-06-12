# Research: sources/linux/include/linux/sizes.h

## Purpose
`sizes.h` defines standard byte-size constants from single bytes through tebibyte-scale values. It gives kernel code readable constants for memory sizes, register window sizes, resource lengths, and alignment values.

## Important APIs/data structures
- Constants include byte values `SZ_1` through `SZ_512`.
- KiB constants include `SZ_1K` through `SZ_512K`, including non-power-of-two convenience values such as `SZ_24K`, `SZ_192K`, and `SZ_384K`.
- MiB constants include `SZ_1M` through `SZ_512M`, again with selected non-power-of-two values.
- GiB/TiB constants include `SZ_1G`, `SZ_2G`, `SZ_4G` through `SZ_512G`, and `SZ_1T` through `SZ_128T`.
- Large constants use `_AC(..., ULL)` to force an unsigned long long constant type.

## Control flow
There is no runtime control flow. The macros expand at compile time to integer constants.

## Dependencies
The header includes `linux/const.h` for `_AC()`, which is needed to make constants usable in C and assembly-compatible contexts.

## Integration points
These macros are widely usable by platform data, memory management, device drivers, resource descriptors, and alignment calculations that need clear size literals.

## Risks
Smaller constants are untyped hexadecimal literals, so expression type and overflow depend on the surrounding arithmetic. Code using sizes above 2 GiB should prefer the provided `_AC(..., ULL)` constants or cast deliberately. These constants are byte counts, not page counts or sector counts.

## Test/build signals
Build signals are mostly compiler use in constant expressions and assembly-compatible contexts. Validation is by successful compilation and static checks for overflow in users that combine these macros with narrower integer types.
