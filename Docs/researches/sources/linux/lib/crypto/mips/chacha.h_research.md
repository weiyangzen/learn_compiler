# Research: sources/linux/lib/crypto/mips/chacha.h

## Purpose

`mips/chacha.h` declares the MIPS architecture ChaCha and HChaCha entry points used by the generic ChaCha wrapper.

## Important APIs and Data Structures

- `chacha_crypt_arch(struct chacha_state *state, u8 *dst, const u8 *src, unsigned int bytes, int nrounds)` is the MIPS stream encryption backend.
- `hchacha_block_arch(const struct chacha_state *state, u32 out[HCHACHA_OUT_WORDS], int nrounds)` is the MIPS HChaCha backend.
- Both prototypes use `asmlinkage` to match assembly calling conventions.

## Control Flow

The header has no runtime control flow. When included by `chacha.c`, it causes the public wrappers to call the MIPS assembly implementations instead of generic C fallbacks.

## Dependencies

The header depends on the ChaCha state type and constants being visible to the including C file, plus `<linux/kernel.h>` for `asmlinkage` and kernel types.

## Integration Points

It is the compile-time connector between `chacha.c` and `mips/chacha-core.S` under `CONFIG_CRYPTO_LIB_CHACHA_ARCH` on MIPS.

## Risks

Prototype drift between this header and the assembly ABI would cause subtle register/stack corruption. The header assumes the including file has included `<crypto/chacha.h>` first, as it references `struct chacha_state` and `HCHACHA_OUT_WORDS`.

## Test and Build Signals

Build signals include clean compilation of `chacha.c` with this header and successful linkage to assembly symbols. Runtime signals are generic-vs-arch equivalence in ChaCha/HChaCha tests.
