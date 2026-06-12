# Research: sources/gcc/libstdc++-v3/include/tr1/tgmath.h

## Purpose
This TR1 wrapper header provides the `<tgmath.h>`-style entry point by forwarding to `tr1/ctgmath`.

## Important APIs/data structures
- Header guard `_GLIBCXX_TR1_TGMATH_H`.
- Includes `bits/requires_hosted.h`.
- Includes `tr1/ctgmath`.

## Control flow
- No runtime behavior.
- The header is a direct hosted-gated include shim.

## Dependencies
- `bits/requires_hosted.h`
- `tr1/ctgmath`

## Integration points
- Preserves TR1 header naming compatibility for type-generic math inclusion in C++.

## Risks
- Local risk is negligible; semantics live in `tr1/ctgmath`.

## Test/build signals
- Build validation is primarily presence and hosted gating of the forwarding header.
