# Research: sources/linux/net/mac80211/aes_cmac.c

## Purpose
`aes_cmac.c` computes AES-CMAC message integrity checks for IEEE 802.11w/BIP management frame protection. It produces a caller-selected MIC length from a CMAC over the management AAD and protected frame body, with special beacon timestamp masking required by the standard.

## Important APIs/Data Structures
- `ieee80211_aes_cmac()` is the exported local helper for CMAC MIC generation.
- `struct aes_cmac_ctx` and `struct aes_cmac_key` come from `<crypto/aes-cbc-macs.h>`.
- `AAD_LEN` fixes the BIP AAD portion at 20 bytes.
- `zero[IEEE80211_CMAC_256_MIC_LEN]` supplies zero bytes for timestamp masking and MIC-field masking.

## Control Flow
The function initializes a CMAC context with the key, feeds the 20-byte AAD, and then checks the frame-control field in the AAD. For beacon frames it feeds eight zero bytes in place of the timestamp, then feeds the frame body after the timestamp up to but excluding the MIC field. For non-beacon frames it feeds the payload up to but excluding the MIC. It then feeds zero bytes for the MIC field, finalizes the CMAC into a full AES block, and copies the requested MIC length to the output buffer.

## Dependencies
- Kernel AES-CMAC helpers from `<crypto/aes-cbc-macs.h>`.
- 802.11 frame helpers from `<net/mac80211.h>`, including `ieee80211_is_beacon()`.
- MIC length constants from local key/mac80211 headers.

## Integration Points
- Declared by `aes_cmac.h`.
- Used by mac80211 management frame protection/BIP code when software CMAC is needed.
- Built into mac80211 through `aes_cmac.o`.

## Risks
- The function assumes `data_len` is large enough to subtract timestamp and MIC lengths; malformed caller lengths could underflow.
- Beacon timestamp masking is protocol-critical; changing offsets breaks BIP interoperability.
- `mic_len` is caller-supplied and must not exceed the local zero/output assumptions.
- The input AAD must contain a valid little-endian frame-control field at its start.

## Test/Build Signals
- Build failures indicate changes in AES-CMAC helper APIs or 802.11 MIC constants.
- Runtime signals include valid BIP-CMAC MIC generation and verification for protected management frames.
- Tests should cover beacon frames, non-beacon management frames, CMAC-128 and CMAC-256 MIC lengths, and invalid-length rejection at higher layers.
