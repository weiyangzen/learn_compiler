# Research: sources/llvm-project/compiler-rt/lib/builtins/fp_fixuint_impl.inc

## Purpose
Generic floating-point to unsigned integer conversion helper for compiler-rt fixed-point libcalls.

## Important APIs/Data Structures
Defines static inline `__fixuint(fp_t a)` using including-file `fixuint_t` and `fp_lib.h` constants and representation helpers. It uses `rep_t` for the source float bit pattern and significand math.

## Control Flow
The helper extracts sign, exponent, and significand. Negative values and negative exponents return zero. Exponents beyond the unsigned integer width saturate to all ones. Other values shift the significand right for fractional truncation or left for larger integer magnitudes.

## Dependencies
Includes `fp_lib.h` and depends on the active `SINGLE_PRECISION`, `DOUBLE_PRECISION`, or `QUAD_PRECISION` configuration from the includer.

## Integration Points
Shared by concrete unsigned `fixuns*` runtime builtins. Its output feeds compiler-generated libcalls for casts from floating types to unsigned integer types.

## Risks
Negative inputs always produce zero; this is intentional but easy to mismatch against target-specific lowering assumptions. Large exponents saturate. NaN/Inf follow exponent handling rather than raising hardware exceptions.

## Test/Build Signals
Compilation of including conversion units is the build signal. Runtime tests should cover negative inputs, sub-unit magnitudes, exact powers of two, max unsigned boundaries, overflow, NaN, and infinity.
