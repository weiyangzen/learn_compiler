# Research: sources/gcc/libiberty/random.c

## Purpose
This file provides BSD-style `random`, `srandom`, `initstate`, and `setstate` routines for libiberty. It implements both a trivial linear congruential generator and higher-quality additive feedback generators with several state sizes.

## Important APIs/data structures
- `srandom` seeds the current generator state.
- `initstate` selects a generator type based on the supplied state-buffer size and initializes that buffer.
- `setstate` switches the active generator to a previously initialized state buffer.
- `random` returns the next pseudo-random value in the range `0..LONG_MAX`.
- Global state includes `randtbl`, `state`, `fptr`, `rptr`, `end_ptr`, `rand_type`, `rand_deg`, `rand_sep`, and lookup arrays `degrees` and `seps`.

## Control flow
Initialization starts from a default 128-byte state table corresponding to `TYPE_3`. `srandom` seeds `state[0]`; for nontrivial generators it fills the state array with a linear congruential recurrence and then advances the generator `10 * rand_deg` times to decorrelate early output. `initstate` saves the old encoded state, chooses `TYPE_0` through `TYPE_4` based on the caller’s buffer length, repoints the global pointers into the caller buffer, seeds it, and stores type plus rear-pointer position in `state[-1]`. `setstate` decodes that metadata and restores the active pointers. `random` either runs the trivial LCG or adds the rear value into the front value, advances the two pointers cyclically, and returns the result with the lowest bit discarded.

## Dependencies
The file depends only on `errno` and a few basic integer macros defined locally when standard headers are suppressed. It is otherwise self-contained.

## Integration points
This is a drop-in supplemental RNG API for code that expects BSD `random` semantics rather than C `rand`. The state-buffer APIs allow callers to maintain multiple independent RNG states, but the active generator itself is process-global.

## Risks
All state is global, so the implementation is not thread-safe. `setstate` trusts encoded metadata in `state[0]` beyond validating the type, so corrupted state can misposition the front/rear pointers. This is a deterministic PRNG suited for compatibility, not modern security use.

## Test/build signals
There is no executable self-test in the file, but the long embedded documentation block and the preserved Berkeley/glibc provenance make it clear this is a compatibility implementation rather than a new design. Error signaling is limited to `errno = EINVAL` for undersized or malformed state buffers.
