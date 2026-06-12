# Research: sources/linux/lib/crypto/powerpc/chacha-p10le-8x.S

## Purpose

`chacha-p10le-8x.S` implements a POWER10 little-endian accelerated ChaCha stream cipher core. It processes multiple 64-byte ChaCha blocks using VSX/vector instructions and is intended for the architecture hook in `chacha.h`.

## Important APIs and Data Structures

- Exported symbol: `chacha_p10le_8x(const struct chacha_state *state, u8 *dst, const u8 *src, unsigned int len, int nrounds)`.
- Macros `SAVE_REGS` and `RESTORE_REGS` preserve GPRs, VMX registers, and VSX registers across the call.
- `QT_loop_8x` and related 4-block logic implement ChaCha quarter rounds over vector lanes.
- `PERMX` supplies vector permutation constants used by `vpermxor` and transposition logic.

## Control Flow

The function saves registers, loads the ChaCha constants/key/counter/nonce from the input state, and handles large block runs with 8-block and 4-block vector loops. Each loop builds vectorized state words, executes repeated column and diagonal double-rounds according to `nrounds`, adds the original state, XORs with source bytes, and writes ciphertext/plaintext. It advances offsets and counters until the requested aligned length is consumed, then restores registers and returns.

## Dependencies

The file includes PowerPC assembler compatibility headers and `linux/linkage.h`. It depends on POWER10-era vector instructions, especially VSX and `vpermxor`, and on callers enabling kernel VSX safely before entry.

## Integration Points

`sources/linux/lib/crypto/powerpc/chacha.h` declares this symbol and calls it from `chacha_p10_do_8x()` for 256-byte-aligned chunks when `CPU_FTR_ARCH_31` is available and SIMD use is allowed. Generic ChaCha code handles small inputs and tails.

## Risks

The implementation is little-endian-specific and assumes the wrapper performs feature and vector-state gating. Register save/restore coverage is large; missing one nonvolatile register would corrupt callers. Counter updates must match the number of generated blocks, and the 8x/4x transition path must not skip or duplicate keystream blocks.

## Test and Build Signals

Build signals include successful assembly for ppc64le with the required instruction set. Runtime signals include ChaCha20 and XChaCha test-vector passes, correct encrypted/decrypted output for lengths crossing 64-, 256-, and 512-byte boundaries, and successful operation with preemption/debug vector-state checks enabled.
