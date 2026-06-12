# Research: sources/llvm-project/libc/src/__support/math/sinhfcoshf_utils.h

## Purpose
`sinhfcoshf_utils.h` contains the shared evaluator for single-precision hyperbolic sine and cosine. It computes `e^x` and `e^-x` together and combines them efficiently for either sinh or cosh.

## Important APIs/Data Structures
The key API is the template `exp_pm_eval<is_sinh>(float x)`. It relies on `ExpBase` constants from `exp10f_utils.h`, including `LOG2_B`, `EXP_2_MID`, split log constants, midpoint bits, and polynomial coefficients.

## Control Flow
The function reduces `x` by computing `k = round(x * log2(e) * 2^5)`, decomposes that into high exponent and mid-table components, forms powers for positive and negative exponents, computes a small residual `dx`, evaluates even and odd polynomial parts for `e^dx`, and combines sums/differences to return either sinh or cosh.

## Dependencies
Dependencies are `exp10f_utils.h` and `multiply_add.h`; the implementation also uses `nearest_integer` when the target macro exposes it through included support.

## Integration Points
`sinhf.h` calls `exp_pm_eval<true>`. Cosh implementations outside the listed files can call `exp_pm_eval<false>`, so changes here have broader hyperbolic-function impact.

## Risks
The evaluator shares expensive polynomial work between two exponentials, so sign errors in sum/difference formulas affect both sinh and cosh. The exponent-bit assembly assumes IEEE double layout and synchronized `ExpBase` table definitions.

## Test/Build Signals
Build signals are primarily compile-time: the header must remain inline, namespace-correct, and compatible with the macro gates visible in the file. Runtime confidence should come from libc math conformance tests for normal values, signed zeros, infinities, NaNs, exception flags, errno behavior, and all active rounding modes. Caller-level sinh and cosh tests should validate this helper, with special attention to residual reduction boundaries, nearest-integer macro selection, and medium-to-large finite inputs.
