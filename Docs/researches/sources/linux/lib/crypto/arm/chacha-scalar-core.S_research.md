# Research: sources/linux/lib/crypto/arm/chacha-scalar-core.S

## Purpose
This ARM scalar assembly file implements ChaCha stream encryption and HChaCha block derivation without NEON. It is the baseline ARM optimized path and fallback when NEON is unavailable or unsuitable.

## Important APIs/data structures
The exported functions are `chacha_doarm(u8 *dst, const u8 *src, unsigned int bytes, const struct chacha_state *state, int nrounds)` and `hchacha_block_arm(const struct chacha_state *state, u32 out[HCHACHA_OUT_WORDS], int nrounds)`. Macros include `_halfround`, `_doubleround`, `_chacha_permute`, and `_chacha`.

## Control flow
`chacha_doarm()` returns immediately for zero length, saves state to the stack, selects ChaCha12 or ChaCha20 based on `nrounds`, and invokes `_chacha`. The macro permutes the state, adds the original state, XORs aligned full blocks through a fast path, or emits a stack keystream and byte/word XORs for partial or unaligned data. It increments the block counter and loops. `hchacha_block_arm()` permutes the state and writes words 0..3 and 12..15.

## Dependencies
It depends on ARM assembler helpers, endian configuration, and the `struct chacha_state` layout used by the C wrapper.

## Integration points
`arm/chacha.h` declares this scalar path and calls it for short buffers, disabled NEON, unsupported CPUs, or contexts where SIMD is not usable.

## Risks
The stack frame encodes state, input/output pointers, and remaining length at fixed offsets. Counter update is split between assembly and the C wrapper, so both must agree on block counts. Aligned fast path and unaligned slow path must stay equivalent.

## Test/build signals
Build should cover ARM architecture levels and endian options. Runtime tests need ChaCha12/20, zero length, partial blocks, unaligned buffers, in-place XOR, and HChaCha vectors.
