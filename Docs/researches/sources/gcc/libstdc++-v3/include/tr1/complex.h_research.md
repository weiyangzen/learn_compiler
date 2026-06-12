# Research: sources/gcc/libstdc++-v3/include/tr1/complex.h

## Purpose
This header is a TR1 compatibility wrapper. It exposes the TR1 complex-number interface by forwarding to `tr1/ccomplex` in hosted builds.

## Important APIs/data structures
- Include guard `_GLIBCXX_TR1_COMPLEX_H`.
- Inclusion of `bits/requires_hosted.h` and `tr1/ccomplex`.
- No declarations or definitions are introduced directly in this file.

## Control flow
- Pure include-level control flow.
- `bits/requires_hosted.h` acts as an environment gate so the wrapper is only meaningful in hosted configurations.
- After the hosted requirement check, the file simply includes the real TR1 complex header.

## Dependencies
- Depends on `bits/requires_hosted.h` and `tr1/ccomplex`.
- Assumes the actual TR1 complex content lives entirely in the included header.

## Integration points
- Part of the libstdc++ TR1 compatibility surface.
- Lets legacy code include `tr1/complex.h` instead of the lower-level wrapper target.
- Integrates with hosted-environment policy rather than PSTL infrastructure.

## Risks
- Functionality is wholly delegated, so any issue is really in `tr1/ccomplex` or hosted-configuration setup.
- In freestanding or otherwise unsupported environments, the hosted requirement can block inclusion.
- The wrapper itself offers no additional compatibility shims beyond include redirection.

## Test/build signals
- Very low implementation complexity; compile-inclusion is the main signal.
- Hosted-versus-non-hosted configuration is the meaningful build dimension.
- Since it adds no declarations, regression risk is mostly include-path and guard correctness.
