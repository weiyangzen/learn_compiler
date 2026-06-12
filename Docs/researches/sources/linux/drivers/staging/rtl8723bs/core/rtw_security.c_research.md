# Research: sources/linux/drivers/staging/rtl8723bs/core/rtw_security.c

## Purpose

`rtw_security.c` implements software-side 802.11 security helpers for the rtl8723bs driver. It covers security type naming, WEP ARC4 encryption/decryption, TKIP Michael MIC and per-packet key mixing, CCMP/AES encrypt/decrypt, BIP management-frame integrity verification, AES-CMAC/OMAC support, WEP key restoration, and TKIP countermeasure handling.

The file is on the packet data path: transmit coalescing calls into it when software encryption is enabled, and receive paths can call the decrypt/verify routines after hardware or software security classification.

## Important APIs/Data Structures

- `security_type_str(u8 value)` maps driver cipher identifiers such as `_WEP40_`, `_TKIP_`, `_AES_`, and `_BIP_` to printable names.
- `rtw_wep_encrypt()` and `rtw_wep_decrypt()` use `struct xmit_frame`, `union recv_frame`, `struct pkt_attrib`, `struct rx_pkt_attrib`, `struct security_priv`, and kernel `arc4_ctx` state to handle WEP IV/key construction and ICV calculation.
- `rtw_secmicsetkey()`, `rtw_secmicappendbyte()`, `rtw_secmicappend()`, `rtw_secgetmic()`, and `rtw_seccalctkipmic()` implement TKIP Michael MIC over the pseudo-header, priority, and payload using `struct mic_data`.
- `phase1()` and `phase2()` implement TKIP key mixing using `Sbox1`, transmitter address, temporal key, and packet number.
- `rtw_tkip_encrypt()` and `rtw_tkip_decrypt()` choose group or unicast keys, derive ARC4 keys from TKIP PN/IV fields, and encrypt/decrypt payload plus ICV.
- `rtw_aes_encrypt()` and `rtw_aes_decrypt()` wrap CCMP helpers such as `aes_cipher()` and `aes_decipher()`.
- `rtw_BIP_verify()` validates 802.11w broadcast/multicast management frame protection with MMIE parsing, IPN replay checks, and `omac1_aes_128()`.
- `rtw_sec_restore_wep_key()` reloads cached WEP keys into CAM entries, and `rtw_handle_tkip_countermeasure()` enforces the TKIP MIC countermeasure timer.

## Control Flow

Transmit WEP and TKIP encryption first validates that the `xmit_frame` has a backing buffer, then starts at `TXDESC_OFFSET`, walks each fragment, derives a per-fragment key from IV/PN material, calculates ICV over the plaintext, encrypts payload, writes encrypted ICV, and advances to the next aligned fragment buffer.

TKIP MIC generation is separate from TKIP ARC4 encryption. `rtw_xmit.c` appends the Michael MIC before software encryption. This file provides the MIC primitive and also exposes `rtw_seccalctkipmic()` for direct MIC calculation from a header/data tuple.

Receive WEP/TKIP decrypt paths pull RX attributes from `union recv_frame`, locate the IV and payload, choose the key from default, group, or station pairwise storage, decrypt in place, and calculate an ICV for comparison. TKIP multicast decrypt explicitly handles the case where a group key has not yet been installed, rate-limiting debug counters by `jiffies`.

CCMP transmit calls `aes_cipher()` for each fragment. CCMP receive calls `aes_decipher()` after selecting a group or unicast key. `aes_decipher()` decrypts CTR blocks, reconstructs the CBC-MAC over AAD/header/payload, re-encrypts the MIC for comparison, and returns `_FAIL` on MIC mismatch.

BIP verification allocates an AAD buffer, copies the management body and MMIE, rejects replayed IPNs and key-id mismatches, zeroes the MIC field, normalizes selected header bits, computes OMAC1/AES-128, compares the received MIC, and updates `mgnt_80211w_IPN_rx` on success.

## Dependencies

This file depends on kernel crypto helpers (`linux/crc32.h`, `linux/unaligned.h`, `crypto/aes.h`, `crypto/utils.h`) and rtl8723bs driver state from `drv_types.h`. It uses endian helpers, jiffies timing, netdev debug logging, skb/frame attribute layouts, `struct adapter`, `security_priv`, station lookup through `rtw_get_stainfo()`, and CAM/key state maintained elsewhere.

The implementation assumes driver-local constants and macros for cipher IDs, WLAN header sizes, TKIP PN extraction, frame type decoding, BIP sizes, and power/security state. It also relies on `security_key_mutex` protection in callers for some management transmit cases rather than taking that mutex internally.

## Integration Points

- `rtw_xmit.c` calls `rtw_wep_encrypt()`, `rtw_tkip_encrypt()`, and `rtw_aes_encrypt()` from `xmitframe_swencrypt()`.
- `rtw_xmit.c` uses the Michael MIC helpers in `xmitframe_addmic()`.
- Station/key selection integrates with `rtw_sta_mgt.c` through `rtw_get_stainfo()`.
- CAM programming and WEP key restoration integrate with WLAN utility CAM helpers in `rtw_wlan_util.c`.
- BIP verification and AES-CMAC integrate with 802.11w management-frame receive handling through `mlme_ext_priv` IPN and `security_priv` BIP key fields.
- TKIP countermeasure handling feeds MLME state and security policy after MIC failure events.

## Risks

- Several routines modify packet buffers in place and trust `hdrlen`, `iv_len`, `icv_len`, `pkt_len`, and `last_txcmdsz`; malformed attributes can produce underflow or out-of-bounds access.
- `aes_decipher()` uses a static `message[MAX_MSG_SIZE]` buffer, which is not naturally reentrant and can be problematic if concurrent decrypt operations reach this code.
- `rtw_aes_decrypt()` appears suspicious: it returns `_FAIL` when `rtw_get_stainfo()` returns a station, then later uses `stainfo` for the unicast key path. If this is not intentional dead/error logic, it can reject valid unicast CCMP frames or dereference a null station.
- WEP decrypt calculates an ICV but does not visibly compare it before returning, so integrity failure propagation depends on omitted callers or hardware validation.
- ARC4 and TKIP code is legacy cryptography retained for compatibility; mistakes in replay, MIC, or key-index checks directly affect link security.
- BIP verification allocates per packet and has many length-derived pointer operations, so IE length validation is important.

## Test/Build Signals

Useful build signals are successful compilation of the staging rtl8723bs driver with crypto ARC4/AES dependencies available and no sparse/endian warnings around unaligned accesses or frame length arithmetic.

Runtime signals include successful WEP/TKIP/CCMP association and data traffic, EAPOL rekey handling, multicast group key installation before multicast decrypt, TKIP MIC failure countermeasure behavior, and 802.11w protected deauth/disassoc BIP verification. Negative tests should include wrong key index, replayed BIP IPN, CCMP MIC mismatch, missing group key, fragmented frames, and malformed short frames.
