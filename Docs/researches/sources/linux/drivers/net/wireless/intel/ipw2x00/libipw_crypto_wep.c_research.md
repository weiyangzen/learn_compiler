# Research: sources/linux/drivers/net/wireless/intel/ipw2x00/libipw_crypto_wep.c

## Purpose
`libipw_crypto_wep.c` implements host-side WEP encryption and decryption for `libipw`. It registers a `libipw_crypto_ops` provider named `"WEP"` with IV insertion, RC4 encryption, CRC32 ICV generation, and key set/get support.

## Important APIs/Data Structures
`struct libipw_wep_data` stores the current IV, WEP key bytes, key length/index, and ARC4 TX/RX contexts. Main routines include `libipw_wep_init()`, `libipw_wep_deinit()`, `libipw_wep_build_iv()`, `libipw_wep_encrypt()`, `libipw_wep_decrypt()`, `libipw_wep_set_key()`, `libipw_wep_get_key()`, and `libipw_wep_print_stats()`.

## Control Flow
Initialization rejects WEP in FIPS mode, allocates state, stores the key index, and seeds the IV randomly. TX verifies headroom/tailroom, pushes a four-byte IV/key-index field after the 802.11 header, avoids weak IV patterns, appends a CRC32 ICV, and ARC4-encrypts payload plus ICV. RX validates frame length and key index, reconstructs the RC4 key from IV plus secret key, decrypts payload plus ICV, verifies CRC32, and removes IV/ICV from the skb.

## Dependencies
The implementation depends on `libipw.h`, ARC4, CRC32, random bytes, FIPS state, `sk_buff` helpers, and sensitive memory freeing.

## Integration Points
`libipw_crypto_wep_init()` registers `"WEP"` with the crypto registry and is called from `libipw_module.c`. `libipw_wx.c` uses it for legacy `SIOCSIWENCODE` and `IW_ENCODE_ALG_WEP`. `libipw_tx.c` and `libipw_rx.c` invoke the MPDU hooks for host-based WEP.

## Risks
WEP is cryptographically obsolete and disabled when `fips_enabled`. The IV/key buffer is small and length validation must remain intact. TX requires enough skb headroom and tailroom supplied by the caller. RX returns different negative values for length/key/ICV problems; callers currently convert them mostly into drops and stats.

## Test/Build Signals
Build requires ARC4 and CRC32 support. Runtime signals include successful WEP key installation through Wireless Extensions, encrypted frame exchange with correct IV/ICV handling, ICV mismatch drops on corrupted frames, FIPS-mode refusal, and clean `"WEP"` registration/unregistration.
