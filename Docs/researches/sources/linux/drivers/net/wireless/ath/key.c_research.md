# Research: sources/linux/drivers/net/wireless/ath/key.c

## Purpose
`key.c` implements shared Atheros hardware key-cache management for WEP, TKIP, CCMP/AES, and clear entries. It maps mac80211 key configuration to Atheros key table register writes and tracks key-cache slot allocation.

## Important APIs and Data Structures
Exported APIs are `ath_hw_keyreset()`, `ath_hw_keysetmac()`, `ath_key_config()`, and `ath_key_delete()`. Important inputs are `struct ath_common`, `struct ath_keyval`, mac80211 `ieee80211_key_conf`, `ieee80211_vif`, `ieee80211_sta`, key bitmaps (`keymap`, `ccmp_keymap`, `tkip_keymap`), `keymax`, and crypt capability flags such as `ATH_CRYPT_CAP_MIC_COMBINED`.

## Control Flow
Key reset clears key, type, and MAC registers and also clears TKIP MIC companion entries. MAC programming encodes unicast/multicast matching into key table MAC registers. Key configuration converts cipher suites to internal key types, chooses a slot based on pairwise/group/AP/adhoc semantics, writes key material in hardware-required register order, and marks occupied bitmap entries. TKIP configuration handles combined or split MIC layouts and reserves companion slots. Deletion clears MAC for CCMP/TKIP main keys to avoid disrupting pending TX, otherwise resets the entry and clears relevant bitmaps.

## Dependencies
The file depends on mac80211/nl80211 cipher definitions, Linux unaligned access helpers, `ath.h`, and register definitions from `reg.h`. It requires hardware register ops and optional write buffering callbacks in `common->ops`.

## Integration Points
Ath PCI/AHB/USB drivers call `ath_key_config()` and `ath_key_delete()` from their mac80211 `set_key` paths. The register layout is shared with `reg.h`; hardware crypto status is consumed by RX/TX paths in individual drivers.

## Risks
Key table ordering is hardware-sensitive; comments warn that paired writes must remain in exact order. TKIP uses companion entries at offsets 32 and 64 depending on MIC layout, so slot reservation mistakes can corrupt unrelated keys. Deleting CCMP/TKIP leaves key material installed and clears only MAC matching for pending-frame safety, which is correct but important for security review. This snapshot contains an apparent duplicated `} else {` in `ath_hw_set_keycache_entry()`, a build risk.

## Test and Build Signals
Build with WEP, TKIP, and CCMP paths enabled. Functional tests should configure/delete pairwise and group keys in AP, station, and adhoc modes, exhaust key cache slots, validate TKIP combined/split MIC layouts, check multicast MAC behavior, and verify RX/TX encryption still works after deletion of keys with pending TX.
