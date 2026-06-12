# Research: sources/linux/net/mac80211/wpa.h

## Purpose

`wpa.h` declares the internal mac80211 WPA/RSN crypto-handler interface for TKIP, CCMP, GCMP, AES-CMAC BIP, AES-GMAC BIP, and Michael MIC processing.

## Important APIs and Data Structures

- Michael MIC declarations: `ieee80211_tx_h_michael_mic_add()` and `ieee80211_rx_h_michael_mic_verify()`.
- TKIP declarations: `ieee80211_crypto_tkip_encrypt()` and `ieee80211_crypto_tkip_decrypt()`.
- CCMP declarations: `ieee80211_crypto_ccmp_encrypt()` and `ieee80211_crypto_ccmp_decrypt()`.
- Protected management declarations: AES-CMAC and AES-GMAC encrypt/decrypt functions.
- GCMP declarations: `ieee80211_crypto_gcmp_encrypt()` and `ieee80211_crypto_gcmp_decrypt()`.
- The exposed types are mac80211 internal TX/RX handler data and handler result enums.

## Control Flow

The header has no executable control flow. It defines the callable crypto stages used by the TX/RX handler pipeline: optional Michael MIC handling, data-frame cipher encapsulation/decapsulation, and management-frame integrity protection.

## Dependencies

It includes skbuff and type definitions plus internal `ieee80211_i.h`, which supplies `struct ieee80211_tx_data`, `struct ieee80211_rx_data`, and result enums.

## Integration Points

`wpa.c` implements the functions. TX/RX path code includes this header to invoke cipher-specific handlers after key selection and before/after hardware offload handling.

## Risks

The declarations expose cipher handlers that depend on prevalidated key/cipher state and SKB layout. Callers must match `mic_len` to the cipher variant for CCMP and AES-CMAC; a mismatch can cause truncation, failed validation, or frame corruption.

## Test and Build Signals

Build signals include prototype consistency with `wpa.c` and successful inclusion from TX/RX handler code. Runtime validation comes from cipher-specific transmit/receive tests, replay handling, hardware offload flag coverage, and protected management frame verification.
