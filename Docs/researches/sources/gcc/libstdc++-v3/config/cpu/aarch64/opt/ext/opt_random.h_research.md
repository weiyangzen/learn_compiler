# Research: sources/gcc/libstdc++-v3/config/cpu/aarch64/opt/ext/opt_random.h

## Purpose
Implements aarch64/NEON-specialized helpers for `__gnu_cxx::simd_fast_mersenne_twister_engine`, accelerating SFMT state recursion and equality checks on little-endian ARM with NEON.

## Important APIs/Data Structures
Defines `__VEXT` shufflevector helpers, inline templates `__aarch64_lsr_128`, `__aarch64_lsl_128`, and `__aarch64_recursion`, and enables optimized engine hooks via `_GLIBCXX_OPT_HAVE_RANDOM_SFMT_GEN_READ` and `_GLIBCXX_OPT_HAVE_RANDOM_SFMT_OPERATOREQUAL`. It specializes `_M_gen_rand()` and `operator==` for the engine template.

## Control Flow
Compilation is gated by `__ARM_NEON` and little-endian byte order. `_M_gen_rand` seeds `__r1`/`__r2` from the tail of `_M_state`, walks the state array in two loops to account for wraparound around `__pos1`, computes new vectors through `__aarch64_recursion`, stores them back, and resets `_M_pos` to zero. `operator==` first compares positions, then XOR-reduces every vector lane and returns true only if the accumulated 128-bit result is zero.

## Dependencies
Depends on NEON vector types such as `__Uint8x16_t` and `__Uint32x4_t`, compiler support for `__builtin_shufflevector`, and the internal layout of `simd_fast_mersenne_twister_engine`.

## Integration Points
Included by `ext/random` internals when the aarch64 optimized extension path is selected. The feature macros advertise to the generic templates that optimized member definitions are available here.

## Risks
Endianness and vector-lane ordering are critical; the header has separate `__VEXT` definitions for big-endian and only enables the optimized implementation on little-endian builds. Any mismatch with the engine state layout or unsupported vector ABI would produce incorrect pseudorandom streams or false equality results.

## Test/Build Signals
Build signal: requires aarch64/ARM NEON support and the optimized random extension path. Test signal: SFMT engine regression tests and statistical/sequence-compatibility tests on NEON-enabled aarch64 builds are the meaningful validation points.
