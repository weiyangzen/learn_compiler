# Research: sources/gcc/libgfortran/intrinsics/trigd.inc

## Purpose
Contains the shared algorithm for degree-valued sine, cosine, and tangent, written against an MPFR-like macro API so it can be reused by both the frontend and the runtime.

## Important APIs and Data Structures
- `SIND(FTYPE x)`, `COSD(FTYPE x)`, `TAND(FTYPE x)`: algorithm bodies emitted when corresponding macros are defined.
- Macro contracts such as `D2R`, `SET_COSD30`, `ISFINITE`, `ENABLE_*`, and the various `mpfr_*`/`mpz_*` operations.
- Special-case constants like `SIND_SMALL_LITERAL`, `COSD_SMALL_LITERAL`, and `TINY_LITERAL`.

## Control Flow
Each function first handles finite-vs-nonfinite inputs, preserves or reconstructs sign information, then performs exact-result checks for special angles after reducing the argument modulo 360 degrees. General cases fold the angle into a small canonical interval using symmetry, convert degrees to radians with split constants, and then call the underlying sine/cosine/tangent primitive. `COSD` has an extra tiny-angle path that can trigger inexact exceptions intentionally, and `TAND` returns infinities at odd multiples of 90 degrees to support reciprocal identities such as cotangent.

## Dependencies
- A complete macro environment supplied by the includer, either MPFR/GMP in the frontend or native floating-point wrappers in the runtime.
- The includer must also define kind/error reporting semantics.

## Integration Points
This file is shared infrastructure, not a standalone translation unit. In libgfortran it is included through `trigd_lib.inc`; in frontend code it can be instantiated against true MPFR/GMP operations for compile-time evaluation or folding.

## Risks
- Correctness relies on the includer’s macros matching MPFR semantics closely enough.
- Angle reduction and exact-case handling are numerically delicate and kind-dependent.
- Because it is shared between frontend and runtime, changes can affect both constant folding and runtime evaluation.

## Test/Build Signals
The strongest signals are exact outputs for canonical angles, small-angle behavior, sign handling of zero and infinity, and agreement between frontend-folded constants and runtime calls. Failures here are likely mathematical, not purely syntactic.
