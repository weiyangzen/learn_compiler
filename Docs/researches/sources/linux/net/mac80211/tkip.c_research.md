# Research: sources/linux/net/mac80211/tkip.c

## Purpose
This file implements TKIP key mixing, IV construction, transmit encryption support, receive decryption support, replay checks, and driver-facing TKIP phase-1 key export/update hooks for mac80211. It provides the software side of TKIP's per-packet RC4 key derivation and integrates that with WEP/ARC4 payload encryption and decryption helpers.

## Important APIs/Data Structures
The exported/public functions in this file are `ieee80211_tkip_add_iv()`, `ieee80211_get_tkip_p1k_iv()`, `ieee80211_get_tkip_rx_p1k()`, `ieee80211_get_tkip_p2k()`, `ieee80211_tkip_encrypt_data()`, and `ieee80211_tkip_decrypt_data()`. The internal helpers are `tkipS()`, `write_tkip_iv()`, `tkip_mixing_phase1()`, `tkip_mixing_phase2()`, and `ieee80211_compute_tkip_p1k()`.

The key state lives in TKIP-specific fields under `struct ieee80211_key`: transmit state `key->u.tkip.tx`, receive state `key->u.tkip.rx[queue]`, replay counters `iv32`/`iv16`, and a transmit spinlock `txlock`. `struct tkip_ctx` stores P1K words, the associated `p1k_iv32`, and state such as `TKIP_STATE_NOT_INIT`, `TKIP_STATE_PHASE1_DONE`, and `TKIP_STATE_PHASE1_HW_UPLOADED`.

## Control Flow
Transmit IV construction starts with `ieee80211_tkip_add_iv()`, which writes the three-byte TKIP IV, key index plus Ext IV bit, and 32-bit IV32 portion derived from the packet number. For transmit key export, `ieee80211_get_tkip_p1k_iv()` locks the transmit TKIP context, recomputes phase 1 only if needed, copies P1K out, and unlocks. `ieee80211_get_tkip_p2k()` parses the IV from the skb payload, ensures phase 1 is current, runs phase 2, and returns the 16-byte RC4 key.

`ieee80211_tkip_encrypt_data()` delegates RC4 key derivation to `ieee80211_get_tkip_p2k()` and then encrypts the payload through `ieee80211_wep_encrypt_data()`. Phase 1 combines the transmitter address, temporal key, and IV32 over eight rounds using the TKIP S-box transformation. Phase 2 derives the per-packet RC4 key from P1K, IV16, and the temporal key.

Receive decryption in `ieee80211_tkip_decrypt_data()` validates minimum payload length, extracts IV16, keyid, and IV32, verifies the Ext IV bit and key index, and performs replay rejection against the per-queue receive context. In `only_iv` mode it accepts the IV and marks phase 1 as hardware-uploaded. Otherwise it recomputes phase 1 when the context is uninitialized or IV32 changes, optionally calls the driver's `update_tkip_key` hook for hardware-uploaded keys, derives the RC4 key with phase 2, and calls `ieee80211_wep_decrypt_data()`. On successful decryption it returns IV32/IV16 to the caller for later replay-state update after MIC verification.

## Dependencies
The implementation depends on Linux unaligned access helpers, byte-order helpers, bit rotation, ARC4 context support, `sk_buff` layout, ieee80211 header length parsing, and mac80211 key/local/sdata structures. It includes local `driver-ops.h`, `key.h`, `tkip.h`, and `wep.h`. Driver integration depends on `drv_update_tkip_key()` and the optional `key->local->ops->update_tkip_key` callback.

## Integration Points
The file is integrated with mac80211 crypto processing through `struct ieee80211_key`, `struct ieee80211_key_conf`, and skb payload layout. It exports helper symbols for drivers or other mac80211 code that need TKIP IV insertion or phase-key material. It also bridges software decryption/encryption with hardware acceleration by uploading updated phase-1 keys when a hardware-backed TKIP key needs them.

## Risks
Correctness is highly sensitive to IV byte ordering, unaligned key reads/writes, and the replay comparison across IV32/IV16. `ieee80211_get_tkip_p2k()` assumes the skb contains an 802.11 header followed by a TKIP IV at the expected location. Receive replay state is not committed here after decryption; callers must honor the returned IV values after MIC validation. The `only_iv` path intentionally skips payload cryptography and changes context state, so misuse could desynchronize software and hardware expectations.

## Test/Build Signals
Build signals include successful compilation against current mac80211 key structures, WEP helpers, and driver operation signatures. Runtime validation should cover TKIP test vectors, packet-number to IV layout, replay rejection including the initial zero exception, hardware-update callback paths, and both transmit and receive phase-key derivation. The decrypt return codes are defined in `tkip.h` and provide observable error signals for no Ext IV, invalid key index, and replay detection.
