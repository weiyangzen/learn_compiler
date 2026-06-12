# Research: sources/linux/lib/math/reciprocal_div.c

## Purpose
This file precomputes reciprocal constants used to replace repeated integer division by a fixed divisor with multiply/shift operations. It supports both basic and advanced reciprocal division helpers.

## Important APIs/Data Structures
The exported APIs are `reciprocal_value(u32 d)` and `reciprocal_value_adv(u32 d, u8 prec)`. They return `struct reciprocal_value` and `struct reciprocal_value_adv`, whose fields are consumed by inline division helpers in kernel headers.

## Control Flow
`reciprocal_value` computes a multiplier for a 32-bit divisor using a 64-bit division of `1 << 32`. `reciprocal_value_adv` handles precision-controlled advanced division by finding divisor scale, multiplier, shift, and adjustment flags for later fast division.

## Dependencies
It depends on reciprocal division headers, integer math helpers, and export support. It uses `fls`, 64-bit arithmetic, and bit-level normalization.

## Integration Points
The precomputed structures are consumed by reciprocal division inline functions elsewhere in the kernel. The object is always built by the math Makefile, making the exported symbols broadly available.

## Risks
Divisor zero is not a meaningful input and would break reciprocal calculation. Off-by-one errors in multiplier or shift selection would produce rare but severe quotient errors. Callers must use the returned structure with the matching reciprocal helper variant.

## Test/Build Signals
There is no listed direct KUnit test for this file. Build coverage is unconditional through the math Makefile; correctness is usually validated by users of reciprocal division helpers.
