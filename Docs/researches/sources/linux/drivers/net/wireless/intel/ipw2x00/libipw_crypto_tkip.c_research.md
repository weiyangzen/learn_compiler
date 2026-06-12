# Research: sources/linux/drivers/net/wireless/intel/ipw2x00/libipw_crypto_tkip.c

## Purpose
`libipw_crypto_tkip.c` implements host-side TKIP for `libipw`, including RC4 per-packet key mixing, ICV handling, Michael MIC add/verify, replay tracking, and TKIP countermeasure flags. It registers a `libipw_crypto_ops` provider named `"TKIP"`.

## Important APIs/Data Structures
`struct libipw_tkip_data` stores the 32-byte TKIP key, TX/RX IV counters, phase-1 mixing caches, replay/MIC/ICV counters, key index, ARC4 contexts, and flags. Key routines are `tkip_mixing_phase1()`, `tkip_mixing_phase2()`, `libipw_tkip_hdr()`, `libipw_tkip_encrypt()`, `tkip_replay_check()`, `libipw_tkip_decrypt()`, `libipw_michael_mic_add()`, `libipw_michael_mic_verify()`, `libipw_tkip_set_key()`, and `libipw_tkip_get_key()`.

## Control Flow
Initialization fails in FIPS mode and otherwise allocates per-key state. Setting a 32-byte key resets state, seeds RX sequence if provided, and starts TX IV16 at one. TX checks countermeasures, prepares the TKIP IV/ExtIV header by running phase-1/phase-2 key mixing, appends an ICV, and ARC4-encrypts payload plus ICV. The MSDU hook appends a Michael MIC before MPDU encryption. RX checks countermeasures, ExtIV, key index, key presence, and replay, decrypts with mixed RC4 key, validates ICV, removes IV/ICV, then defers final RX sequence update until Michael MIC verification succeeds.

## Dependencies
This file depends on `libipw.h`, ARC4, CRC32, `michael_mic()`, Wireless Extensions MIC failure events, `sk_buff` helpers, FIPS state, and net debug logging.

## Integration Points
`libipw_crypto_tkip_init()` registers `"TKIP"` with the crypto registry and `libipw_module.c` initializes it. `libipw_wx.c` selects it for `IW_ENCODE_ALG_TKIP`. `libipw_tx.c` uses both MSDU and MPDU encryption hooks; `libipw_rx.c` uses MPDU decrypt before reassembly and MSDU MIC verification after reassembly.

## Risks
TKIP has complex sequencing: updating RX counters before MIC verification would weaken replay handling, so the staged `rx_iv*_new` flow is important. FIPS mode disables TKIP initialization. Incorrect headroom/tailroom, phase cache invalidation, or endian handling can corrupt packets. Michael MIC failures generate wireless events and increment counters; callers must implement countermeasure policy consistently.

## Test/Build Signals
Build requires ARC4, CRC32, and Michael MIC support. Runtime signals include successful WPA/TKIP traffic, valid MIC failure events on bad MICs, replay and ICV counters remaining stable under normal traffic, countermeasure flag drops when enabled, and clean `"TKIP"` registration/unregistration.
