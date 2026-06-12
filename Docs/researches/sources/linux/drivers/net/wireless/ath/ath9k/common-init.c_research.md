# Research: sources/linux/drivers/net/wireless/ath/ath9k/common-init.c

## Purpose
`common-init.c` provides shared initialization of supported 2 GHz/5 GHz channels, legacy rates, HT capabilities, and chainmask-derived MCS support for ath9k common code.

## Important APIs/Data Structures
- Exported APIs are `ath9k_cmn_init_channels_rates()`, `ath9k_cmn_setup_ht_cap()`, and `ath9k_cmn_reload_chainmask()`.
- Static channel tables `ath9k_2ghz_chantable` and `ath9k_5ghz_chantable` map center frequencies to `hw_value` indices used by private channel storage.
- Static `ath9k_legacy_rates` maps mac80211 bitrates to Atheros hardware rate codes and short-preamble codes.
- `struct ieee80211_supported_band` entries in `common->sbands` are populated here.

## Control Flow
- Channel/rate initialization validates total channel count, allocates device-managed channel tables for supported bands, copies static definitions, and assigns rates.
- HT setup marks HT support, sets 20/40, SM power-save, SGI, DSSS/CCK, LDPC/STBC capabilities according to hardware caps/revisions, computes TX/RX stream counts from chainmasks, and fills MCS masks.
- Chainmask reload updates HT capabilities for each supported band when HT is available.

## Dependencies
- Depends on `common.h`, Linux export support, mac80211 channel/rate/HT structures, hardware capability flags, and chip revision predicates.
- Uses `ath9k_cmn_count_streams()` from `common.c`.

## Integration Points
- Called during device registration to expose bands/rates/HT caps to mac80211.
- Chainmask reload supports runtime or module-parameter changes that alter supported stream counts.
- `hw_value` assignments integrate directly with `ath9k_cmn_get_channel()`.

## Risks
- Channel table indices must stay consistent with `ATH9K_NUM_CHANNELS` and hardware private channel arrays.
- HT capability flags are hardware-specific; over-advertising features can cause association or throughput failures.
- MCS TX/RX stream mismatch encoding must match mac80211 expectations.

## Test/Build Signals
- `BUILD_BUG_ON` validates channel table size at compile time.
- Runtime signals include wiphy band/rate exposure, HT association capability negotiation, and debug log of TX/RX streams.
