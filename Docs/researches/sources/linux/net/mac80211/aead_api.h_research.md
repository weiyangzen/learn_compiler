# Research: sources/linux/net/mac80211/aead_api.h

## Purpose
`aead_api.h` declares the mac80211-local AEAD helper interface used by AES-CCM and AES-GCM wrappers. It hides the lower-level crypto request mechanics behind key setup, encrypt, decrypt, and free functions.

## Important APIs/Data Structures
- `aead_key_setup_encrypt(const char *alg, const u8 key[], size_t key_len, size_t mic_len)` creates a configured `struct crypto_aead`.
- `aead_encrypt()` consumes a transform, nonce/IV block, AAD, payload, payload length, and MIC buffer.
- `aead_decrypt()` mirrors encryption while authenticating the payload plus MIC.
- `aead_key_free()` releases the transform.
- The only exposed data structure is the opaque `struct crypto_aead` from the kernel crypto API.

## Control Flow
The header has no executable control flow. It defines the compile-time contract that inline mode-specific headers and implementation files use to call the shared AEAD helper implementation.

## Dependencies
- Includes `<crypto/aead.h>` and `<linux/crypto.h>`.
- Requires Linux integer aliases such as `u8` and `size_t` from included kernel headers.
- Implemented by `aead_api.c`.

## Integration Points
- Included by `aes_ccm.h` and `aes_gcm.h`.
- Indirectly used by CCMP and GCMP packet protection code through those wrappers.
- Built as part of the mac80211 object set in the local `Makefile`.

## Risks
- Signature changes require synchronized updates to both CCM/GCM inline wrappers and `aead_api.c`.
- The function names are generic within the mac80211 directory, so accidental external exposure or duplicate helper naming would be confusing.
- Callers must understand that encryption/decryption operate in place and that MIC storage is separate.

## Test/Build Signals
- Compile-time coverage comes from all users of `aes_ccm.h` and `aes_gcm.h`.
- Link-time failures surface if `aead_api.o` is removed from the Makefile or function prototypes drift.
- Runtime crypto validation comes from CCMP/GCMP association and packet protection paths.
