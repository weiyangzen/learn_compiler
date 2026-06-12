# Research: sources/linux/lib/random32.c

## Purpose
This file implements the kernel's seeded pseudo-random `rnd_state` helper based on the combined Tausworthe lfsr113 generator. It is explicitly for pseudo-randomness without external seeding requirements and directs callers needing stronger randomness to `get_random_u32()` or `get_random_bytes()`.

## Important APIs/Data Structures
The exported APIs are `prandom_u32_state(struct rnd_state *state)`, `prandom_bytes_state(struct rnd_state *state, void *buf, size_t bytes)`, and `prandom_seed_full_state(struct rnd_state __percpu *pcpu_state)`. The state contains four LFSR words `s1..s4`, and valid seeding requires minimum values enforced through `__seed()`.

## Control Flow
`prandom_u32_state()` advances all four Tausworthe components and returns their XOR. `prandom_bytes_state()` fills whole `u32` chunks via unaligned stores, then emits remaining bytes from one more generated word. `prandom_seed_full_state()` iterates possible CPUs, obtains four random seeds with `get_random_bytes()`, seeds each per-CPU state, and warms it up by generating ten values.

## Dependencies
The file depends on kernel types, percpu helpers, export infrastructure, `get_random_bytes()`, unaligned stores, and optional initcall support for selftests. The selftest depends on `CONFIG_RANDOM32_SELFTEST`.

## Integration Points
Other kernel tests and helpers can use `rnd_state` for deterministic or cheap pseudo-random streams. The rbtree test in this work item uses `prandom_seed_state()` from the same API family, making this file part of the local test support ecosystem.

## Risks
This generator is not cryptographic. Callers sharing one `rnd_state` must provide their own serialization if concurrent use matters. Seeding below the required thresholds would break recurrence assumptions, so all seed paths must use the helper macros. The selftest vectors lock in exact output behavior, making algorithm changes compatibility-sensitive.

## Test/Build Signals
With `CONFIG_RANDOM32_SELFTEST`, `prandom_state_selftest()` runs at `core_initcall`, checks seed boundary vectors and GSL-derived iteration vectors, and logs pass/fail messages. Exported symbol resolution is the normal build signal for modules using these helpers.

