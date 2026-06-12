# Research: sources/linux/net/mac80211/aes_gmac.h

## Purpose
`aes_gmac.h` declares the mac80211 AES-GMAC helper interface used for BIP-GMAC management frame protection. It defines the fixed AAD and nonce sizes expected by the implementation.

## Important APIs/Data Structures
- `GMAC_AAD_LEN` is 20 bytes, matching the BIP management frame AAD length.
- `GMAC_NONCE_LEN` is 12 bytes, matching the nonce material copied into the GCM IV.
- `ieee80211_aes_gmac_key_setup()` creates a configured `struct crypto_aead` transform.
- `ieee80211_aes_gmac()` computes the MIC.
- `ieee80211_aes_gmac_key_free()` releases the transform.

## Control Flow
The header has no runtime control flow. It defines constants and prototypes consumed by BIP-GMAC callers and implemented in `aes_gmac.c`.

## Dependencies
- Includes `<linux/crypto.h>` for `struct crypto_aead` visibility.
- Requires kernel integer and size types from included headers.
- Implementation depends on the kernel crypto `gcm(aes)` algorithm.

## Integration Points
- Implemented by `aes_gmac.c`.
- Used by mac80211 software management-frame protection code for BIP-GMAC-128 and BIP-GMAC-256.
- Linked into mac80211 through the local Makefile.

## Risks
- Changing the constants would break the implementation's IV and AAD layout.
- The API does not encode key strength; callers must pair key length with the intended cipher suite.
- Callers must provide buffers with lengths compatible with the implementation's MIC-field subtraction.

## Test/Build Signals
- Compile-time signal is successful symbol resolution against `aes_gmac.o`.
- Runtime signal is valid BIP-GMAC MIC generation and rejection of tampered protected management frames by higher-level verification code.
- Key setup should be tested for both accepted and rejected key lengths.
