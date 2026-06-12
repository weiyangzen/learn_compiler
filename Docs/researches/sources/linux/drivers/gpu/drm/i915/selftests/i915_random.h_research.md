# Research: sources/linux/drivers/gpu/drm/i915/selftests/i915_random.h

## Purpose
Declares the i915 selftest random helper API and macros for deriving deterministic random states from the global selftest seed.

## Important APIs/Data Structures
- `I915_RND_STATE_INITIALIZER(seed)`: creates and seeds a `struct rnd_state`.
- `I915_RND_STATE(name)`: seeds from `i915_selftest.random_seed`.
- `I915_RND_SUBSTATE(name, parent)`: derives a substream from another state.
- `i915_prandom_u32_max_state()`: fast bounded random using `mul_u32_u32()` and `upper_32_bits()`.
- Prototypes for shuffle, random order, 64-bit random, and random offset helpers.

## Control Flow
Macros expand at declaration sites to initialize local `struct rnd_state` variables. The inline bounded helper consumes one 32-bit random value and scales it into `[0, ep_ro)`.

## Dependencies
Includes Linux math and prandom headers plus `../i915_selftest.h` for the global seed. The implementation lives in `i915_random.c`.

## Integration Points
Included by selftests such as GTT, request, syncmap, VMA, and memory-region tests to make random workloads reproducible.

## Risks
Random streams are deterministic only if callers use the provided seed macros consistently. The bounded helper assumes `ep_ro` is meaningful for the caller; zero bounds collapse to zero and may hide caller mistakes.

## Test/Build Signals
Compile failures catch prototype or include drift. Runtime reproducibility is visible through the harness log line containing `st_random_seed`.
