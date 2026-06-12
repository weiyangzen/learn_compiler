# Research: sources/linux/drivers/gpu/tests/gpu_random.h

## Purpose

This header declares the GPU test randomization helpers and provides macros for seeded `rnd_state` initialization. It is a temporary test utility location intended to be moved to common library code later.

## Important APIs/Data Structures

- `GPU_RND_STATE_INITIALIZER(seed__)` creates and seeds a local `struct rnd_state`.
- `GPU_RND_STATE(name__, seed__)` declares a named seeded random state.
- Function declarations cover `gpu_random_order()`, `gpu_random_reorder()`, and `gpu_prandom_u32_max_state()`.

## Control Flow

- The initializer macro creates a block expression, seeds the state with `prandom_seed_state()`, and returns it.
- Test code passes the resulting state pointer to helper functions in `gpu_random.c`.

## Dependencies

- `<linux/prandom.h>` provides `struct rnd_state` and seeding.
- The implementation is in `gpu_random.c`.
- Consumers must include Linux integer types before or through this header context.

## Integration Points

- Included by `gpu_buddy_test.c` for randomized allocation order and reproducible seeded pseudo-random behavior.
- Shared with any future GPU KUnit tests that need simple deterministic random ordering.

## Risks

- Macro block expressions are GNU C-specific, which is acceptable in kernel code but not portable outside it.
- The temporary location means future migration can require include-path updates.
- The macros create local state by value; callers should avoid surprising lifetime assumptions.

## Test/Build Signals

- Compiling `gpu_buddy_test.c` validates macro and function declarations.
- Linkage against `gpu_random.o` validates declarations match definitions.
- Reproducible KUnit failures depend on the seed logged by the caller.
