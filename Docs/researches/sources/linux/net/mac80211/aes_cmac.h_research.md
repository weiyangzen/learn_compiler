# Research: sources/linux/net/mac80211/aes_cmac.h

## Purpose
`aes_cmac.h` declares the mac80211 AES-CMAC MIC helper used for BIP/802.11w management frame protection. It exposes a narrow software-CMAC API without leaking implementation details.

## Important APIs/Data Structures
- `ieee80211_aes_cmac()` accepts an `aes_cmac_key`, 802.11 AAD, frame data, total data length, MIC output buffer, and requested MIC length.
- `struct aes_cmac_key` is imported from `<crypto/aes-cbc-macs.h>`.

## Control Flow
The header contains no executable control flow. It provides the prototype consumed by BIP-related mac80211 code and implemented in `aes_cmac.c`.

## Dependencies
- Includes `<crypto/aes-cbc-macs.h>` for key and CMAC context definitions.
- Requires standard kernel integer and size types available through included headers.

## Integration Points
- Implemented by `aes_cmac.c`.
- Included by software management-frame protection code that needs CMAC MIC generation.
- Linked into mac80211 through the `aes_cmac.o` object in the local `Makefile`.

## Risks
- Signature changes require coordinated updates to all BIP-CMAC callers.
- The API leaves length validation to the implementation and caller; misuse can cause incorrect MICs or underflow in the implementation.
- It does not encode whether the requested MIC is CMAC-128 or CMAC-256, so callers must pass the correct key and MIC length pairing.

## Test/Build Signals
- Compile-time signal is successful inclusion by CMAC users and symbol resolution against `aes_cmac.o`.
- Runtime signal is successful BIP-CMAC MIC calculation for protected management frames.
- Negative verification should reject altered frame bodies, AAD, and MIC fields.
