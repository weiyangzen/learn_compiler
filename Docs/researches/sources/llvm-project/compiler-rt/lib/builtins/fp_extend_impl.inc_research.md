# Research: sources/llvm-project/compiler-rt/lib/builtins/fp_extend_impl.inc

## Purpose
Generic include implementation for widening one floating-point format into another. It is parameterized by `fp_extend.h` macros/types and exists so concrete builtins such as half-to-single or single-to-double can share IEEE-754 conversion logic.

## Important APIs/Data Structures
Defines static inline `__extendXfYf2__(src_t a)`. It consumes `src_t`, `dst_t`, `src_rep_t`, `dst_rep_t`, exponent/significand constants, `srcToRep`, `dstFromRep`, sign/exponent/significand extractors, and `construct_dst_rep`. Denormal support can require `src_rep_t_clz` through `clz_in_sig_frac`.

## Control Flow
The function decomposes the source into sign, exponent, and significand fraction. Normal numbers get a biased exponent adjustment and significand left shift. Inf/NaN values copy the all-ones exponent and widen the payload. Denormals either copy directly when exponent layouts match or are renormalized with CLZ before constructing the destination representation. Zero returns signed zero.

## Dependencies
Includes `fp_extend.h`, which is outside this work item but provides the conversion contract. It also relies on compiler builtins such as `__builtin_unreachable` when a denormal path is impossible for the chosen parameters.

## Integration Points
Used by concrete compiler-rt floating conversion objects. The integration contract is macro-heavy: callers must define a coherent source/destination format pair before including this file.

## Risks
Incorrect format constants silently produce wrong bit layouts. Denormal handling depends on CLZ availability unless the path is unreachable. The implementation assumes matching integer/floating endianness and IEEE quiet-NaN payload conventions.

## Test/Build Signals
Build signal is successful compilation of each including conversion unit. Behavioral tests should cover zero, signed zero, normal exponent rebiasing, denormal renormalization, infinity, quiet/signaling NaNs, and payload preservation.
