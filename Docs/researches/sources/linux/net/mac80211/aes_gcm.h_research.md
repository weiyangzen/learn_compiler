# Research: sources/linux/net/mac80211/aes_gcm.h

## Purpose
`aes_gcm.h` provides mac80211 AES-GCM convenience wrappers for GCMP-family packet protection. It adapts the 802.11 AAD layout to the shared AEAD helper and fixes key setup to the kernel `gcm(aes)` algorithm with the GCMP MIC length.

## Important APIs/Data Structures
- `GCM_AAD_LEN` documents the expected maximum GCM AAD buffer size as 32 bytes.
- `ieee80211_aes_gcm_encrypt()` encrypts payload data and writes the MIC using `aead_encrypt()`.
- `ieee80211_aes_gcm_decrypt()` decrypts and authenticates payload data using `aead_decrypt()`.
- `ieee80211_aes_gcm_key_setup_encrypt()` creates a `gcm(aes)` AEAD transform with `IEEE80211_GCMP_MIC_LEN`.
- `ieee80211_aes_gcm_key_free()` releases the transform.

## Control Flow
The header is implemented as static inline wrappers. Encrypt and decrypt read the first two bytes of the AAD as a big-endian length, pass the AAD body at `aad + 2`, and delegate AEAD request handling to `aead_api.c`. Key setup delegates to the common helper with a fixed GCM algorithm and GCMP tag length.

## Dependencies
- Depends on `aead_api.h`.
- Depends on 802.11 GCMP MIC constants visible through included mac80211 headers in callers.
- Depends on kernel endian helpers for the length-prefixed AAD buffer.

## Integration Points
- Used by mac80211 WPA/GCMP software crypto code.
- Shares AEAD infrastructure with `aes_ccm.h`.
- Compiles inline into caller translation units while requiring `aead_api.o` at link time.

## Risks
- The length-prefixed AAD convention must match caller construction exactly.
- The key setup helper fixes the MIC length to `IEEE80211_GCMP_MIC_LEN`; variants with different tag lengths would need a separate wrapper.
- In-place AEAD operation requires writable payload and MIC buffers with correct lengths.
- Kernel crypto providers for `gcm(aes)` must be available for software fallback paths.

## Test/Build Signals
- Build signals come from successful compilation of GCMP users and linkage against `aead_api.o`.
- Runtime signals include successful software GCMP encryption/decryption and MIC failure on tampered packets.
- Coverage should include supported key lengths and AAD edge cases produced by 802.11 header variants.
