# Research: sources/linux/include/uapi/linux/const.h

## Purpose
This header provides shared constant-construction, bit, alignment, and rounding macros that can be used from both C and assembly-facing UAPI headers.

## Important APIs/Data Structures
Important macros are `_AC`, `_AT`, `_UL`, `_ULL`, `_BITUL`, `_BITULL`, `_BIT128`, `__ALIGN_KERNEL`, `__ALIGN_KERNEL_MASK`, `__KERNEL_DIV_ROUND_UP`, and `__KERNEL_DIV_ROUND_CLOSEST`.

## Control Flow
There is no runtime flow. In assembly mode constants are emitted without C suffixes or casts; in C mode they gain type suffixes, casts, `typeof`-based alignment, and expression-safe rounding behavior.

## Dependencies
The header is standalone, but `_BIT128` is only available outside assembly because direct 128-bit constants are not supported for assembler use.

## Integration Points
It integrates with many UAPI headers that need typed bit masks or alignment macros without breaking assembly inclusion.

## Risks
Macros evaluate arguments in expression contexts and can expose compiler-specific `typeof` behavior. Rounding closest has documented undefined behavior for some signed/unsigned divisor combinations.

## Test/Build Signals
Build signals include successful inclusion from C and assembly contexts. Test signals include expected suffix expansion, bit-mask width behavior, alignment calculations, and division rounding for positive and negative inputs in C.
