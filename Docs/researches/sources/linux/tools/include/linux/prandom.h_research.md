# Research: sources/linux/tools/include/linux/prandom.h

## Purpose

`prandom.h` provides a small deterministic pseudo-random generator compatible with Linux tools users that need repeatable non-cryptographic randomness. It is explicitly for pseudo-randomness without external entropy.

## Important APIs/Data Structures

`struct rnd_state` stores four 32-bit Tausworthe state words. `prandom_seed_state(struct rnd_state *state, u64 seed)` expands a 64-bit seed into valid minimum state values through `__seed()`. `prandom_u32_state(struct rnd_state *state)` advances all four state words with the local `TAUSWORTHE` macro and returns their xor.

## Control Flow

Seeding folds high and low seed bits, then clamps each state component to architecture-defined minimums. Generation is straight-line state mutation: each of `s1` through `s4` is transformed, then the four words are combined into one `u32`.

## Dependencies

The header includes `<linux/types.h>` for `u32`, `u64`, and fixed-width aliases. It has no out-of-line implementation dependency because all functions are `static inline`.

## Integration Points

It integrates with host tools that copied kernel algorithms expecting `prandom_u32_state()` and `struct rnd_state`. Typical uses are randomized iteration, hash seeding for tests, or synthetic workload generation where reproducibility matters.

## Risks

The generator is not cryptographically secure and should not be used for secrets, ASLR, or security decisions. Identical seeds produce identical sequences. Callers sharing one `rnd_state` across threads need external locking.

## Test/Build Signals

Signals include compilation under the tools include path and deterministic sequence tests for known seeds. Additional tests should verify minimum seed handling for zero or small seed values and that repeated calls mutate the state.
