# Research: sources/gcc/libquadmath/math/complex.c

## Purpose
Collects a small set of quad-complex convenience APIs: absolute value, `e^{ix}`, argument, power, and cosine via a hyperbolic-cosine transform.

## Important APIs/Data Structures
- Public APIs: `cabsq`, `cexpiq`, `cargq`, `cpowq`, `ccosq`.
- Local macros: `REALPART`, `IMAGPART`, `COMPLEX_ASSIGN`.
- Dependencies: `hypotq`, `sincosq`, `atan2q`, `cexpq`, `clogq`, `ccoshq`.

## Control Flow
Each exported function is short and mostly transformational. `cabsq` forwards to `hypotq`, `cexpiq` computes sine/cosine and assembles a complex result, `cargq` uses `atan2q`, `cpowq` evaluates `cexpq(power * clogq(base))`, and `ccosq` rewrites complex cosine as `ccoshq(-i*x)`.

## Dependencies
Depends on `quadmath-imp.h`, optional `<fenv.h>`, and the broader quadmath real/complex function set.

## Integration Points
This file ties together other complex primitives rather than implementing large kernels itself. `cpowq` in particular is an integration hub because it composes `clogq` and `cexpq` semantics.

## Risks
The transformation-based implementations inherit branch-cut and special-value behavior from their dependencies. `cpowq` is especially sensitive to `clogq` principal values, while `ccosq` depends on `ccoshq` preserving the expected rotated semantics.

## Test/Build Signals
No tests are embedded. Build success requires the referenced helper functions to be present; runtime behavior is largely delegated to those helpers rather than controlled locally.
