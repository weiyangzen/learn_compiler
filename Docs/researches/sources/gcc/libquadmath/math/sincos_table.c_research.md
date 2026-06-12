# Research: sources/gcc/libquadmath/math/sincos_table.c

## Purpose
This file is a pure data module for quad-precision trig reduction. It defines `__sincosq_table`, a precomputed table of high and low parts of `cos` and `sin` values for evenly spaced nodes from `0.1484375 + n / 128.0`, covering the reduced-argument region just beyond the polynomial-only range and up through the first value above `pi/4`.

## Important APIs/Data Structures
- `const __float128 __sincosq_table[]`: flattened table storing four values per node: cosine high part, cosine low tail, sine high part, sine low tail.
- The layout is consumed through symbolic offsets in kernel files:
  - `SINCOSL_COS_HI`
  - `SINCOSL_COS_LO`
  - `SINCOSL_SIN_HI`
  - `SINCOSL_SIN_LO`
- `quadmath-imp.h` supplies `__float128` support types and visibility/configuration glue.

## Control Flow
There is no executable control flow. The file contributes a translation-unit-level constant array initialized from generated literals. Comments document the sampling scheme and the precision split strategy.

## Dependencies
- `quadmath-imp.h`
- Downstream consumers rely on the table layout remaining stable.
- Generation comments indicate GMP was used offline to compute the constants, but GMP is not a build-time dependency of this file.

## Integration Points
- `sincosq_kernel.c` and `sinq_kernel.c` index into this table during reduced-argument evaluation.
- The table enables the kernels to decompose `x = h + l`, look up `sin(h)`/`cos(h)`, then combine those with polynomial approximations of `sin(l)` and `cos(l) - 1`.

## Risks
- The array is layout-sensitive; any reordering or insertion would silently break kernel indexing.
- Accuracy depends on the documented split precision of high and low parts. Regeneration must preserve both node spacing and split semantics.
- Because the data is hand-embedded, transcription or truncation errors would surface only as numeric drift in trig results.

## Test/Build Signals
- Build signal: compilation is trivial and should only fail if `__float128` support or the local quadmath headers are misconfigured.
- Runtime signal: correctness is indirectly exercised by quadmath `sinq`, `cosq`, and `sincosq` accuracy tests, especially around the `0.1484375` threshold and values near `pi/4`.
- A useful regression target is continuity across the polynomial/table boundary and quadrant-reduced paths that consume this table.
