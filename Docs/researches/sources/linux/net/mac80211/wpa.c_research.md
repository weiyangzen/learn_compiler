# Research: sources/linux/net/mac80211/wpa.c

## Purpose

`wpa.c` implements mac80211 software crypto handlers for TKIP, CCMP, GCMP, AES-CMAC BIP, and AES-GMAC BIP, including Michael MIC generation/verification and PN/replay tracking.

## Important APIs and Data Structures

- TKIP/Michael APIs: `ieee80211_tx_h_michael_mic_add()`, `ieee80211_rx_h_michael_mic_verify()`, `ieee80211_crypto_tkip_encrypt()`, and `ieee80211_crypto_tkip_decrypt()`.
- CCMP/GCMP APIs: `ieee80211_crypto_ccmp_encrypt()`, `ieee80211_crypto_ccmp_decrypt()`, `ieee80211_crypto_gcmp_encrypt()`, and `ieee80211_crypto_gcmp_decrypt()`.
- Management protection APIs: `ieee80211_crypto_aes_cmac_encrypt()`, `ieee80211_crypto_aes_cmac_decrypt()`, `ieee80211_crypto_aes_gmac_encrypt()`, and `ieee80211_crypto_aes_gmac_decrypt()`.
- Important state includes `struct ieee80211_key`, per-cipher PN/replay/error counters, `struct ieee80211_tx_data`, `struct ieee80211_rx_data`, `struct ieee80211_rx_status`, MMIE structures, and AES/TKIP transform contexts.

## Control Flow

TX handlers set the Protected bit, honor hardware crypto flags, reserve or emit cipher headers, increment atomic transmit PN counters, compute AAD/nonces, append MIC/ICV/MMIE space, and call the appropriate AES/TKIP helper when software encryption is required. RX handlers verify frame type and length, linearize when software crypto needs contiguous bytes, extract PN/IPN, reject replayed frames unless hardware validated them, decrypt or verify MIC when hardware did not, update receive PN state, and remove cipher headers/MICs before continuing.

Michael MIC flow is separate: TKIP TX appends a MIC before encryption unless hardware fully owns it, and RX verifies or reports MIC failure to cfg80211, including AP-specific group-key rejection behavior.

## Dependencies

The file depends on skbuff, IEEE 802.11 definitions, AES crypto headers, constant-time comparison helpers, internal `ieee80211_i.h`, `tkip.h`, `aes_ccm.h`, `aes_cmac.h`, `aes_gmac.h`, `aes_gcm.h`, and `wpa.h`. It also integrates with cfg80211 MIC-failure reporting.

## Integration Points

mac80211 TX/RX handler chains call these functions based on selected keys and cipher suites. Hardware crypto offload flags determine whether software only reserves header space, generates IV/MMIE, or performs full cryptography. Key installation code supplies cipher transforms and per-cipher PN arrays. cfg80211 receives Michael MIC failure notifications for countermeasures.

## Risks

PN byte order, AAD masking, nonce construction, and MIC lengths are security-critical. Replay checks must update PN only after successful validation. Hardware offload flags have many combinations, making header/MIC stripping paths fragile. Management-frame protection differs from data-frame encryption and uses IPN/MMIE semantics. The listed source contains visible duplicated braces/returns in several functions, so this snapshot should be treated as having compile-risk markers independent of the intended crypto design.

## Test and Build Signals

Build signals include successful compilation with TKIP, AES-CCM, AES-GCM, AES-CMAC, AES-GMAC, and mac80211 key structures. Runtime signals include known-answer encrypt/decrypt tests per cipher, replay rejection and counter increments, correct MIC failure reporting, correct behavior with `RX_FLAG_DECRYPTED`, `RX_FLAG_MIC_STRIPPED`, `RX_FLAG_PN_VALIDATED`, and hardware IV/MMIE generation flags, plus successful protected management frame verification.
