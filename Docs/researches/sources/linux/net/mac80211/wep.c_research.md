# Research: sources/linux/net/mac80211/wep.c

## Purpose

`wep.c` implements mac80211 software WEP encryption/decryption and the TX/RX crypto-handler glue for legacy WEP-protected data and shared-key authentication frames.

## Important APIs and Data Structures

- Initialization and raw crypto helpers: `ieee80211_wep_init()`, `ieee80211_wep_encrypt_data()`, and `ieee80211_wep_decrypt_data()`.
- Frame-level helpers: `ieee80211_wep_encrypt()`, internal IV add/remove/decrypt helpers, and crypto handlers `ieee80211_crypto_wep_encrypt()` and `ieee80211_crypto_wep_decrypt()`.
- Key state uses `struct ieee80211_key`, `struct ieee80211_key_conf`, `local->wep_iv`, `local->wep_tx_ctx`, and `local->wep_rx_ctx`.
- Packet handling is based on `struct sk_buff`, `struct ieee80211_hdr`, and RX/TX status flags.

## Control Flow

Initialization seeds the global WEP IV randomly. TX sets the Protected bit, inserts or reserves the IV, avoids known weak IV patterns, appends ICV room for software crypto, builds an RC4 key from IV plus secret key bytes, computes CRC32 ICV, and encrypts payload plus ICV. RX verifies that the frame is protected, checks IV/ICV length and key index, decrypts with RC4, compares ICV, trims ICV, and removes IV; hardware-decrypted frames may only need IV/ICV stripping.

## Dependencies

The implementation depends on CRC32, random bytes, unaligned access helpers, ARC4 context support, skbuff mutation helpers, public mac80211 frame definitions, and internal key/local structures from `ieee80211_i.h` and `wep.h`.

## Integration Points

`util.c` calls `ieee80211_wep_encrypt()` for shared-key authentication transaction 3. TX and RX handler chains call the crypto handlers when a WEP key is selected. Hardware crypto flags determine whether software supplies IV bytes, reserves IV space, or performs full encryption/decryption.

## Risks

WEP is cryptographically obsolete, but the implementation must remain wire-compatible. IV insertion/removal uses `skb_push()`, `memmove()`, `skb_pull()`, and tail trimming, so headroom/tailroom and header-length mistakes can corrupt frames. Replay protection is not provided here beyond key-index and ICV checks. The listed source shows a duplicated `return RX_DROP_U_NO_IV;` line in the hardware-decrypt path, which is a build/review signal for this snapshot even though the documented intent is clear.

## Test and Build Signals

Build signals include successful compilation with ARC4, CRC32, and mac80211 key structures. Runtime signals include correct IV/key-index bytes, weak-IV skipping, successful encrypt/decrypt round trips for WEP40/WEP104, expected drops for short frames, wrong key index, ICV mismatch, and correct behavior when RX flags indicate decrypted, IV stripped, or ICV stripped frames.
