# Research: sources/linux/crypto/chacha.c

## Purpose
Registers generic Crypto API skcipher wrappers for ChaCha20, XChaCha20, and XChaCha12 stream ciphers on top of the common ChaCha library primitives.

## Important APIs/Data Structures
- `struct chacha_ctx`: key words plus round count.
- `chacha20_setkey()`, `chacha12_setkey()`, shared `chacha_setkey()`.
- `chacha_stream_xor()`: common walk-based stream generation path.
- `crypto_chacha_crypt()`, `crypto_xchacha_crypt()`.
- `struct skcipher_alg algs[]`: three algorithm registrations.

## Control Flow
Key setup enforces a 256-bit key, decodes it into eight little-endian words, and records the round count. Standard ChaCha20 requests call `chacha_stream_xor()` directly with the request IV. XChaCha derives a subkey by running `hchacha_block()` over the first 128 nonce bits, constructs a 16-byte “real IV” from stream position plus remaining nonce bytes, and then reuses the same stream-XOR helper.

`chacha_stream_xor()` uses `skcipher_walk_virt()` to iterate over the request buffers, rounding intermediate segments down to the 64-byte block size except for the final chunk, and calls `chacha_crypt()` for each walked region.

## Dependencies
- `crypto/chacha.h` library helpers (`chacha_init`, `chacha_crypt`, `hchacha_block`).
- Crypto API skcipher walking infrastructure.

## Integration Points
- Exposes public names `chacha20`, `xchacha20`, and `xchacha12` plus `-lib` driver names.
- Serves as the skcipher child for constructions like ChaCha20-Poly1305.

## Risks
- Nonce layout for XChaCha is encoded manually; any IV-format change would need synchronized updates across users.
- Stream ciphers rely on caller-side nonce uniqueness; this file does not enforce policy beyond IV size.

## Test/Build Signals
- Registers three skcipher algorithms in bulk.
- No embedded tests; correctness depends on shared ChaCha library behavior and Crypto API testing.
