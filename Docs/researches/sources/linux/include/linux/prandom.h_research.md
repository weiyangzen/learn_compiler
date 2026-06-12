# Research: sources/linux/include/linux/prandom.h

## Purpose
Declares the fast pseudo-random generator state API for non-cryptographic random data.

## Important APIs/data structures
`struct rnd_state` stores four 32-bit generator state words. APIs include `prandom_u32_state()`, `prandom_bytes_state()`, `prandom_seed_full_state()`, and `prandom_init_once()`. Inline helpers `__seed()` and `prandom_seed_state()` initialize state words from a 64-bit seed while enforcing minimum values.

## Control flow
Callers seed per-CPU or local state, then generate u32 values or byte buffers. `prandom_init_once()` uses `DO_ONCE` to seed per-CPU state only once.

## Dependencies
Depends on kernel types, once helpers, percpu storage, and random subsystem seeding. This is not a cryptographic randomness interface.

## Integration points
Used by code needing fast deterministic-ish randomization, tests, hashing perturbation, or randomized scheduling choices where cryptographic strength is not required.

## Risks
Using prandom for secrets is unsafe. Reusing predictable seeds produces repeatable streams. State access must be protected or per-CPU/local to avoid races.

## Test/build signals
Build users of prandom state APIs. Runtime checks should verify deterministic output for fixed seeds when expected, nonzero state initialization, and no use in cryptographic contexts.
