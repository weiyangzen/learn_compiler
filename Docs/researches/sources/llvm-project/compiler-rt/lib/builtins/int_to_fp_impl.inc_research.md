# Research: sources/llvm-project/compiler-rt/lib/builtins/int_to_fp_impl.inc

## Purpose
Generic implementation for converting signed or unsigned integers to IEEE-style floating-point destinations.

## Important APIs/Data Structures
Defines static inline `__floatXiYf__(src_t a)` using parameter types and constants from `int_to_fp.h`: `src_t`, `usrc_t`, `dst_t`, `dst_rep_t`, `dstSigBits`, `clzSrcT`, `DST_REP_C`, and `dstFromRep`.

## Control Flow
Zero returns `0.0`. Signed sources are converted to magnitude using a sign mask. The helper counts significant bits, chooses either exact left alignment or rounded right reduction to destination mantissa width, performs round-to-nearest/ties-to-even using P/Q/R bits, adjusts exponent if rounding carries, and packs sign, biased exponent, and significand into the destination representation.

## Dependencies
Includes `int_to_fp.h`; depends on CLZ helpers for the source width and target floating representation typedefs.

## Integration Points
Shared by concrete `float*` and `floatuns*` compiler-rt conversion wrappers.

## Risks
Rounding boundary cases and signed minimum conversion are the main correctness risks. The implementation assumes destination exponent range is sufficient for the selected integer width, which holds for the configured compiler-rt conversions.

## Test/Build Signals
Build signal is wrapper compilation. Tests should cover zero, signed min/max, unsigned max, powers of two, values just above mantissa precision, halfway rounding, and carry into a new exponent.
