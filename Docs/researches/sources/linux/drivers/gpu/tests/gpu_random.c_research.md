# Research: sources/linux/drivers/gpu/tests/gpu_random.c

## Purpose

This file provides small randomization helpers used by GPU tests, especially the GPU buddy KUnit suite. It offers bounded pseudo-random numbers and randomized order arrays backed by a caller-provided `rnd_state`.

## Important APIs/Data Structures

- `gpu_prandom_u32_max_state()` returns a bounded value in `[0, ep_ro)` using multiplication and `upper_32_bits()`.
- `gpu_random_reorder()` shuffles an existing `unsigned int` array.
- `gpu_random_order()` allocates an identity order array and shuffles it.
- All three helpers are exported with `EXPORT_SYMBOL`.

## Control Flow

- `gpu_random_order()` allocates `count` entries, initializes them from `0` to `count - 1`, then calls `gpu_random_reorder()`.
- `gpu_random_reorder()` iterates every index and swaps it with a pseudo-random index.
- `gpu_prandom_u32_max_state()` scales `prandom_u32_state()` by the bound and returns the high 32 bits.

## Dependencies

- Linux random state API from `<linux/random.h>`.
- Kernel allocation via `kmalloc_array()`.
- `swap()`, `upper_32_bits()`, and integer types from Linux headers.
- Local declarations in `gpu_random.h`.

## Integration Points

- `gpu_buddy_test.c` uses these helpers to randomize allocation range order reproducibly from a logged seed.
- Exported symbols allow other test modules to reuse the helpers.

## Risks

- `gpu_random_reorder()` chooses each swap index from the full count, not from the remaining suffix, so the shuffle is adequate for tests but not a strict Fisher-Yates implementation.
- `gpu_prandom_u32_max_state(0, state)` always returns 0; callers should avoid zero bounds if that is invalid.
- Callers own the allocated array returned by `gpu_random_order()` and must free it.

## Test/Build Signals

- Link success of GPU test modules confirms exported helper availability.
- Re-running KUnit with a fixed seed should reproduce the same randomized order.
- Static analysis should verify callers free arrays returned by `gpu_random_order()`.
