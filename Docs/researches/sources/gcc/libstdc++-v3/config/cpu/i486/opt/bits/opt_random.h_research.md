# Research: sources/gcc/libstdc++-v3/config/cpu/i486/opt/bits/opt_random.h

## Purpose
Adds an SSE3-optimized specialization of `std::normal_distribution<double>::__generate` for x86, producing two Gaussian samples at a time with vector math while handling a wide range of underlying URNG ranges.

## Important APIs/Data Structures
Includes `<pmmintrin.h>` when `__SSE3__` is available and specializes `normal_distribution<double>::__generate`. It uses SSE intrinsics such as `_mm_set_epi64x`, `_mm_and_si128`, `_mm_hadd_pd`, `_mm_mul_pd`, `_mm_add_pd`, and `_mm_storeu_pd`.

## Control Flow
If a saved sample exists, the function consumes it first. The main loop generates pairs of uniform variates mapped into `[-1, 1)`, using several range-adaptation branches depending on the URNG span and whether the range is a power of two; it rejects candidates outside the unit circle, computes the Box-Muller multiplier, stores two transformed outputs at once, and advances. If one output remains, it falls back to the scalar adaptor path, stores one value, and caches the other in `_M_saved`.

## Dependencies
Depends on SSE3 intrinsics, `<random>` internals such as `__detail::_Power_of_2` and `_Adaptor`, and the member layout of `normal_distribution<double>`.

## Integration Points
Included by internal `<random>` machinery on x86/i486-family builds with SSE3 enabled. It overrides the generic generation routine for a performance-critical distribution.

## Risks
The implementation is dense and relies on exact handling of URNG ranges to avoid modulo bias and overflow when constructing 52-bit mantissas. Hardware support is guarded by `__SSE3__`; building or dispatching incorrectly would either fail compilation or produce invalid samples.

## Test/Build Signals
Build signal: requires `__SSE3__` and the x86 optimized random path. Test signal: distribution regression tests, determinism/compatibility checks, and statistical sanity tests on SSE3-capable x86 builds are the key validators.
