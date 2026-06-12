# Research: sources/gcc/libquadmath/printf/gmp-impl.h

## Purpose
This header is the local GMP-style infrastructure layer for libquadmath `printf` conversion code. It defines limb types, visibility attributes, copy/zero helpers, internal symbol renaming, and the prototypes/macros that connect the mpn subset together.

## Important APIs/Data Structures
- Type definitions:
  - `mp_limb_t`, `mp_limb_signed_t`
  - `mp_ptr`, `mp_srcptr`
  - `mp_size_t`, `mp_exp_t`
- Limb-width selection based on target ABI, including LLP64 special handling.
- Utility macros:
  - `MPN_COPY_INCR`, `MPN_COPY_DECR`, `MPN_ZERO`
  - `MPN_MUL_N_RECURSE`
  - `attribute_hidden`
- Internal symbol renaming through `__MPN(x)` to `__quadmath_mpn_*`.
- Prototypes for all local mpn primitives and float128 extraction/construction helpers.
- Inline helper `mpn_add_1`.

## Control Flow
There is no runtime algorithm here except in the inline `mpn_add_1` helper, which:
1. adds a single limb to a limb vector;
2. propagates carry until it clears or the vector ends;
3. copies the untouched suffix if source and destination pointers differ.
Most of the file is compile-time configuration and interface wiring.

## Dependencies
- `<stdlib.h>`
- `quadmath-imp.h`
- `longlong.h`
- target compiler builtins such as `__builtin_alloca`

## Integration Points
- Every mpn source in this subset includes this header.
- It is the main point where generic GMP-derived code is retargeted into libquadmath symbol names and target properties.
- Formatting code depends on the float128 extraction/construct interfaces declared here.

## Risks
- Limb-width and ABI selection are central; a mistake here invalidates every arithmetic primitive.
- The local namespace mapping must stay consistent across all source files to avoid duplicate or unresolved symbols.
- The helper macros encode overlap expectations and recursion thresholds used by multiplication routines.

## Test/Build Signals
- Build signal: this header influences nearly every `printf` mpn object, so configuration issues usually produce broad compile or link failures.
- Functional signal: end-to-end decimal conversion tests are the best way to validate the combined type/ABI setup.
- Portability signal: LLP64, LP64, and 32-bit-limb configurations deserve explicit coverage because the header branches on those properties.
