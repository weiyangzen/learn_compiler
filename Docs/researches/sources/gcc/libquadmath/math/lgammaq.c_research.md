# Research: sources/gcc/libquadmath/math/lgammaq.c

## Purpose
Provides the main quad-precision log-gamma implementation, including the exported `lgammaq` wrapper and the sign-reporting worker `__quadmath_lgammaq_r`.

## Important APIs/Data Structures
- `__float128 lgammaq(__float128 x)` and `__float128 __quadmath_lgammaq_r(__float128 x, int *signgamp)`.
- Static helpers `neval` and `deval`.
- Large families of rational-approximation coefficient tables (`RN*`, `RD*`, Stirling-series coefficients, split constants).
- Cross-file helpers `__quadmath_lgamma_negq` and `__quadmath_lgamma_productq`.

## Control Flow
- The exported wrapper delegates to `__quadmath_lgammaq_r` and discards the sign output.
- `__quadmath_lgammaq_r` first handles non-finite values, signed zero, and negative arguments.
- Negative arguments in `(-50, -2)` are delegated to `__quadmath_lgamma_negq`; more general negative values use the reflection formula with `sinq`, `floorq`, and a recursive positive-side call.
- Positive arguments below about `13.5` use many interval-specific rational approximations centered near roots and minima of `lgamma`.
- Larger arguments switch to Stirling-style asymptotics with correction terms and split constants to limit cancellation.

## Dependencies
- Includes `quadmath-imp.h`.
- Calls `signbitq`, `floorq`, `fabsq`, `logq`, `sinq`, and the companion files `lgammaq_neg.c` and `lgammaq_product.c`.

## Integration Points
- This is the hub of the `lgammaq` family: `lgammaq_neg.c` handles a difficult negative subrange and `lgammaq_product.c` supplies an accuracy helper used there.
- Consumers that need the sign of `Gamma(x)` must use the `_r` variant or the global sign mechanism layered above it.

## Risks
- The file mixes recursion, reflection, many approximation windows, and sign bookkeeping; edits require careful numerical validation.
- Accuracy relies on the specific polynomial centers and split constants embedded throughout the file.

## Test/Build Signals
- The source embeds many peak relative-error claims for distinct approximation regions.
- Tests should cover poles, negative non-integers, the handoff to `__quadmath_lgamma_negq`, intervals near local extrema/zeros, and large positive arguments.
