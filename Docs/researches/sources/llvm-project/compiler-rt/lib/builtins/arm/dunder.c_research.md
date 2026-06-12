# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/dunder.c

## Purpose
Repairs underflowed double-precision soft-float results by denormalizing and re-rounding.

## Important APIs/Data Structures
Exports `__compiler_rt_dunder`. The input `x` is an intermediate IEEE value scaled upward for underflow handling, and `errsign` tells whether the true result was above, below, or exactly equal to `x`.

## Control Flow
The function extracts sign and biased exponent, returns directly when no denormalization is needed, flushes to signed zero when too many bits are lost, otherwise forms a full mantissa, adjusts it using `errsign`, shifts into denormal position, and rounds to nearest-even.

## Dependencies
Includes `stdint.h`. It uses local constants for sign bit, mantissa width, and underflow bias.

## Integration Points
Soft-float arithmetic jumps to this helper after the main path computes a normalized intermediate with an exponent below the target representable range.

## Risks
Risks are round-to-even mistakes at halfway cases, mishandling `errsign`, off-by-one `bits_lost` thresholds, and signed-zero preservation.

## Test/Build Signals
Build signals are plain C compilation. Runtime tests should cover exact underflow, rounded-up and rounded-down intermediates, smallest denormals, largest denormals, and values flushing to signed zero.

## Source Notes
This report is based on the listed file only. The file has 79 source lines. Exported or macro-level symbols detected here: `__compiler_rt_dunder`. Includes detected here: `stdint.h`.
