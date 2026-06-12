# Research: sources/gcc/libgfortran/intrinsics/trigd_lib.inc

## Purpose
Adapts the generic degree-trigonometry algorithm to libgfortran runtime code by mapping its MPFR/GMP-style operations onto native floating-point and integer primitives.

## Important APIs and Data Structures
- Macro definitions for `FTYPE`, literal suffixes, math-function names, infinity handling, and fake `mpfr_*` / `mpz_*` operations.
- Exported prototypes for the instantiated `SIND`, `COSD`, and `TAND` functions when enabled.
- Inclusion of `trigd.inc`, which consumes the compatibility layer.

## Control Flow
The file defines a large macro compatibility shim: numeric constants are converted to the target kind, `mpfr_*` operations are mapped to native arithmetic or libm calls, and integer divisibility checks are implemented with plain C integers. Once the environment is ready, it includes `trigd.inc` to emit the actual function bodies, then undefines the compatibility macros to avoid leaking them into subsequent instantiations.

## Dependencies
- Macro definitions supplied by `trigd.c`, such as `KIND`, precision constants, and optional backend overrides like `SIN`, `COS`, `FMA`, or `COPYSIGN`.
- `trigd.inc` for the shared algorithm.

## Integration Points
This file is the bridge layer between kind-specific configuration in `trigd.c` and the generic algorithm in `trigd.inc`. It is central to making the same algorithm usable without linking MPFR into the runtime.

## Risks
- The fake MPFR/GMP layer only approximates those APIs; semantic mismatch can produce subtle numerical differences from the frontend path.
- Integer helpers such as `mpfr_get_z` assume angles reduced near integers are safe to cast into plain `int`.
- Heavy macro use increases the chance of accidental name collisions or incomplete cleanup.

## Test/Build Signals
Signals should focus on whether each instantiated runtime symbol behaves consistently with the generic algorithm and whether alternate backend overrides, such as POWER IEEE128 names, compile and link correctly.
