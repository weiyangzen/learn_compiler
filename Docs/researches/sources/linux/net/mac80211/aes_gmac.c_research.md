# Research: sources/linux/net/mac80211/aes_gmac.c

## Purpose
`aes_gmac.c` computes AES-GMAC MICs for IEEE 802.11 BIP-GMAC-128 and BIP-GMAC-256. It uses the kernel GCM AEAD implementation in authentication-only mode, arranging AAD, management frame data, zeroed MIC bytes, and output MIC in scatterlists.

## Important APIs/Data Structures
- `ieee80211_aes_gmac()` calculates a GMAC MIC over AAD and management frame content.
- `ieee80211_aes_gmac_key_setup()` allocates `gcm(aes)`, applies the key, and fixes auth size to `IEEE80211_GMAC_MIC_LEN`.
- `ieee80211_aes_gmac_key_free()` frees the AEAD transform.
- `GMAC_AAD_LEN` and `GMAC_NONCE_LEN` are declared in `aes_gmac.h`.
- `struct scatterlist sg[5]` supports the beacon-specific split around the timestamp field.

## Control Flow
The MIC function rejects frames shorter than the GMAC MIC length, allocates a request plus zero/MIC scratch and copied AAD, and checks whether the protected frame is a beacon. Beacon frames use five scatterlist entries so the timestamp is replaced with eight zero bytes before the rest of the frame body and zeroed MIC field. Non-beacon frames use four entries: AAD, data without MIC, zeroed MIC field, and output MIC. It builds a 16-byte GCM IV from the 12-byte nonce plus zeros and a final counter byte of `0x01`, sets crypt length to zero, sets associated-data length to AAD plus data length, runs `crypto_aead_encrypt()`, and frees sensitive request memory.

## Dependencies
- Kernel AEAD and AES block-size definitions from `<crypto/aead.h>` and `<crypto/aes.h>`.
- 802.11 helpers and constants from `<net/mac80211.h>` and local key headers.
- Allocation and scatterlist facilities from the kernel core.

## Integration Points
- Declared by `aes_gmac.h`.
- Used by BIP-GMAC management frame protection paths.
- Built into mac80211 through `aes_gmac.o`.
- Uses the same kernel `gcm(aes)` primitive as GCMP wrappers but for authentication-only BIP.

## Risks
- Caller must provide `data_len` including the trailing MIC field; this function subtracts `IEEE80211_GMAC_MIC_LEN` internally.
- Beacon timestamp masking depends on fixed 802.11 management frame layout.
- Scatterlist associated-data length is `GMAC_AAD_LEN + data_len`, while crypt length is zero; this is subtle and provider compatibility matters.
- `GFP_ATOMIC` allocation can fail in constrained contexts.
- Nonce construction must remain exactly compatible with BIP-GMAC rules.

## Test/Build Signals
- Build failures usually indicate crypto AEAD/AES API or 802.11 constant changes.
- Runtime signals include successful BIP-GMAC MIC generation for beacon and non-beacon protected management frames.
- Tests should cover GMAC-128 and GMAC-256 keys, invalid short frames, wrong nonce/AAD rejection in verification paths, and beacon timestamp masking.
