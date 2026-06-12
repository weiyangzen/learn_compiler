# Research: sources/linux/lib/crypto/chacha20poly1305.c

## Purpose

`chacha20poly1305.c` implements the kernel library's ChaCha20-Poly1305 and XChaCha20-Poly1305 AEAD operations, including linear-buffer and scatterlist in-place forms.

## Important APIs and Data Structures

- `chacha20poly1305_encrypt()` and `chacha20poly1305_decrypt()` operate on contiguous buffers with a 64-bit nonce.
- `xchacha20poly1305_encrypt()` and `xchacha20poly1305_decrypt()` derive a subkey from a 192-bit nonce.
- `chacha20poly1305_encrypt_sg_inplace()` and `chacha20poly1305_decrypt_sg_inplace()` process scatterlists in place.
- `struct chacha_state` tracks stream-cipher state, and `struct poly1305_desc_ctx` tracks authentication state.
- Local unions reuse temporary storage for keys, nonces, one-time Poly1305 keys, tags, lengths, and partial keystream blocks.

## Control Flow

For contiguous encryption, the code loads the key, initializes ChaCha with a zero counter and nonce, encrypts an all-zero block to derive the Poly1305 key, authenticates associated data with 16-byte padding, encrypts plaintext, authenticates ciphertext with padding, authenticates little-endian AD/ciphertext lengths, writes the tag after ciphertext, and clears sensitive state. Decryption computes and compares the tag first with `crypto_memneq()` and only decrypts on success.

XChaCha setup calls HChaCha with the first 16 nonce bytes to derive a subkey, then builds a normal ChaCha nonce from eight zero bytes plus the final eight nonce bytes. The scatterlist helper maps segments atomically, authenticates ciphertext before decrypting or after encrypting, handles partial ChaCha blocks across segment boundaries, and has a fallback path when the authentication tag is not in the currently mapped segment.

## Dependencies

The file depends on ChaCha, Poly1305, constant-time comparison utilities, scatterlist mapping APIs, `ZERO_PAGE(0)` for zero padding/keystream input, unaligned endian helpers, and module/export infrastructure.

## Integration Points

The exported AEAD helpers are used by kernel code that needs a library implementation rather than the full crypto API transform interface. It integrates directly with `chacha.c`, `chacha-block-generic.c`, `poly1305` library functions, and `memneq.c`. Scatterlist APIs make it suitable for packet or page-backed buffers.

## Risks

Nonce reuse with the same key is catastrophic for ChaCha20-Poly1305 and is not enforced by this library. The scatterlist path relies on careful `sl` accounting to locate tags across segment boundaries. Decryption must not release plaintext before tag verification; the contiguous path respects this, while the in-place path authenticates old ciphertext before XORing when decrypting. The helper rejects `src_len > INT_MAX` for scatterlists due to signed loop accounting.

## Test and Build Signals

Expected test signals include `sources/linux/lib/crypto/tests/chacha20poly1305_kunit.c` passing linear and scatterlist vectors, including short ciphertext rejection, partial-block lengths, AD padding, and tag-at-segment-boundary cases. Build signals include exports resolving when ChaCha and Poly1305 library support are enabled.
