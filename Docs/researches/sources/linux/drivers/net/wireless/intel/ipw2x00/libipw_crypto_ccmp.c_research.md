# Research: sources/linux/drivers/net/wireless/intel/ipw2x00/libipw_crypto_ccmp.c

## Purpose
`libipw_crypto_ccmp.c` implements host-side CCMP encryption and decryption for `libipw`, using the kernel AEAD crypto API for AES-CCM. It supplies a `libipw_crypto_ops` provider named `"CCMP"`.

## Important APIs/Data Structures
The core private state is `struct libipw_ccmp_data`, holding the temporal key, TX/RX packet numbers, replay/decrypt/error counters, key index, `crypto_aead *tfm`, and AAD scratch buffers. Important routines include `libipw_ccmp_init()`, `libipw_ccmp_deinit()`, `ccmp_init_iv_and_aad()`, `libipw_ccmp_hdr()`, `libipw_ccmp_encrypt()`, `ccmp_replay_check()`, `libipw_ccmp_decrypt()`, `libipw_ccmp_set_key()`, `libipw_ccmp_get_key()`, and `libipw_ccmp_print_stats()`.

## Control Flow
Initialization allocates state and `ccm(aes)`. Setting a 16-byte key resets state while preserving the transform, installs the key, sets the MIC length, and optionally seeds the RX PN from a sequence. TX increments the six-byte PN, inserts the CCMP header, constructs nonce/AAD from the 802.11 header, appends MIC space, and calls `crypto_aead_encrypt()`. RX validates minimum length, ExtIV, key index, key presence, and replay ordering, then decrypts/authenticates in place; on success it updates RX PN and removes the CCMP header and MIC.

## Dependencies
The implementation depends on `libipw.h`, kernel `sk_buff` manipulation, `ieee80211_hdr` helpers, scatterlists, `crypto/aead.h`, and the `"ccm(aes)"` crypto provider. It uses net debug rate limiting for error reports.

## Integration Points
`libipw_crypto_ccmp_init()` registers the `"CCMP"` ops with the registry in `libipw_crypto.c`; `libipw_module.c` calls it during module initialization. `libipw_wx.c` selects it for `IW_ENCODE_ALG_CCMP`, while TX/RX paths call its MPDU hooks through `libipw_crypto_ops`.

## Risks
AAD and nonce construction must exactly match 802.11 CCMP rules; address, QoS, or A4 handling errors break authentication. Replay state is per crypto context, so key-index and station scoping must be correct in callers. The code assumes sufficient headroom/tailroom from TX allocation and valid header lengths. Crypto allocation uses `CRYPTO_ALG_ASYNC` but requests are used synchronously; provider behavior must be compatible.

## Test/Build Signals
Build requires AES-CCM crypto API availability. Runtime signals include successful WPA2/CCMP association, no CCMP format/replay/decrypt counter growth during normal traffic, correct key retrieval sequence values, and successful module load/unload with `"CCMP"` registered and unregistered.
