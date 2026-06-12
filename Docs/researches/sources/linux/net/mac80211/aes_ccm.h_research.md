# Research: sources/linux/net/mac80211/aes_ccm.h

## Purpose
`aes_ccm.h` provides the mac80211 AES-CCM convenience wrappers used for CCMP-family 802.11 encryption. It maps 802.11 AAD formatting to the shared AEAD helper API and fixes the crypto algorithm name to `ccm(aes)`.

## Important APIs/Data Structures
- `CCM_AAD_LEN` documents the expected maximum CCM AAD buffer size as 32 bytes.
- `ieee80211_aes_key_setup_encrypt()` creates a `ccm(aes)` AEAD transform with caller-specified key and MIC lengths.
- `ieee80211_aes_ccm_encrypt()` passes the nonce block, AAD body, payload, and MIC to `aead_encrypt()`.
- `ieee80211_aes_ccm_decrypt()` passes the same fields to `aead_decrypt()`.
- `ieee80211_aes_key_free()` releases the transform.

## Control Flow
All functions are static inline wrappers. The encrypt/decrypt paths interpret the first two bytes of the AAD buffer as a big-endian AAD length, pass `aad + 2` as the actual associated-data start, and delegate all crypto request work to `aead_api.c`.

## Dependencies
- Depends on `aead_api.h` for key setup, encryption, decryption, and free operations.
- Depends on big-endian helpers such as `be16_to_cpup()`.
- Callers must provide the 802.11 CCM nonce block and AAD buffer in the expected length-prefixed layout.

## Integration Points
- Used by mac80211 WPA/CCMP code that needs software AES-CCM operations.
- Shares the common AEAD implementation with GCM wrappers.
- Its object code is emitted into each translation unit that includes the header because the wrappers are inline.

## Risks
- The `aad + 2` convention is easy to misuse; callers must allocate and fill the two-byte length prefix before invoking these helpers.
- MIC length is accepted at key setup time, so CCMP and CCMP-256 callers must pass the correct tag size.
- Any change in kernel crypto algorithm naming for CCM would break setup.
- In-place operation means caller-owned payload and MIC buffers must be correctly sized and writable.

## Test/Build Signals
- Build signals come from successful compilation of WPA/CCMP users and availability of `aead_api` symbols.
- Runtime signals include successful software CCMP encryption/decryption and rejection of frames with invalid MICs.
- Interoperability should be tested for normal CCMP MIC lengths and any extended key-length variants that use the same wrapper.
