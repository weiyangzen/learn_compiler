# Research: sources/llvm-project/libc/src/__support/math/cospif.h

## Purpose
Implements `math::cospif(float x)`, computing cos(pi*x) directly to exploit integer and half-integer structure.

## Important APIs/Data Structures
Exports `LIBC_INLINE float cospif(float x)`. It uses `sincosf_utils_internal`, `FPBits<float>`, `multiply_add`, and CPU FMA feature selection.

## Control Flow
Very small inputs return a 1 - epsilon correction. Large integer-valued float ranges return +/-1 by parity, larger finite values return 1, and infinities return NaN with invalid. Normal inputs reduce x modulo a pi-scaled table grid, evaluate sin/cos for the fractional part, combine table terms, and handle exact zero products.

## Dependencies
Depends on `sincosf_utils.h`, `FEnvImpl`, `FPBits`, `multiply_add`, common support, config/optimization macros, and CPU FMA feature macros.

## Integration Points
Specialized cospi backend sharing the sincosf reduction/tables with `cosf.h` but using pi-multiplied argument semantics.

## Risks
Large integer parity handling and exact half-integer zeros are subtle. Infinity/domain behavior differs from plain cos because input is scaled by pi conceptually.

## Test/Build Signals
Signals include exact integer and half-integer cases, large float integer ranges, NaN/Inf checks, tiny input rounding, and sampled reference comparisons of cos(pi*x).
