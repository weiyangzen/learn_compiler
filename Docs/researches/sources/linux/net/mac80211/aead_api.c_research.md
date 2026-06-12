# Research: sources/linux/net/mac80211/aead_api.c

## Purpose
`aead_api.c` provides small mac80211 wrappers around the kernel crypto AEAD API. It centralizes allocation, scatterlist setup, encryption/decryption request construction, key setup, authentication tag sizing, and sensitive cleanup for AES-CCM and AES-GCM users in mac80211.

## Important APIs/Data Structures
- `aead_encrypt()` encrypts in place using AAD, payload, nonce/IV block, and an output MIC buffer.
- `aead_decrypt()` decrypts and verifies in place using the same AAD, payload, nonce/IV block, and MIC buffer.
- `aead_key_setup_encrypt()` allocates a `struct crypto_aead`, sets the key, and configures the requested authentication tag length.
- `aead_key_free()` releases the transform.
- `struct aead_request` plus `struct scatterlist sg[3]` describe AAD, data, and MIC buffers to the crypto layer.

## Control Flow
Encryption allocates one zeroed request block plus private crypto request storage and a copied AAD tail. It initializes three scatterlist entries, binds the AEAD transform, sets crypt length to `data_len`, sets associated-data length to the AAD entry length, calls `crypto_aead_encrypt()`, and frees the request with `kfree_sensitive()`.

Decryption follows the same allocation and scatterlist pattern but rejects zero-length payloads and sets crypt length to `data_len + mic_len` so the authentication tag participates in verification. Key setup allocates the named algorithm with async-capable flags, applies key material, applies auth size, and frees the transform on any setup error.

## Dependencies
- Kernel crypto AEAD APIs from `<crypto/aead.h>`.
- Scatterlist helpers from `<linux/scatterlist.h>`.
- Error-pointer conventions from `<linux/err.h>`.
- Callers must supply nonce/IV blocks and AAD formatted according to the selected AEAD mode.

## Integration Points
- Declared by `aead_api.h`.
- Used by `aes_ccm.h` for CCMP-style CCM operations.
- Used by `aes_gcm.h` for GCMP-style GCM operations.
- Built into mac80211 through `aead_api.o` in the local `Makefile`.

## Risks
- Allocations use `GFP_ATOMIC`, so large AAD lengths or memory pressure can fail in atomic contexts.
- AAD is copied into request-owned memory, but data and MIC buffers are caller-owned and modified in place.
- Scatterlist shape assumes exactly three segments: AAD, data, and MIC. Crypto algorithm behavior must remain compatible with this layout.
- Incorrect MIC length from `crypto_aead_authsize()` or caller-provided buffers can corrupt adjacent memory.
- Decryption intentionally rejects `data_len == 0`; callers needing authentication-only verification must use a different path.

## Test/Build Signals
- Build failures usually indicate crypto AEAD API, scatterlist, or include changes.
- Runtime signals include successful CCMP/GCMP key setup, packet encryption/decryption, and MIC verification.
- Negative tests should cover allocation failure, invalid key lengths, invalid auth sizes, wrong MICs, and zero-length decrypt input.
