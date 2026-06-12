# Research: sources/linux/drivers/net/wireless/ath/ath9k/common.c

## Purpose
`common.c` provides shared ath9k/ath9k_htc utility logic for RX acceptance, RX postprocessing, rate and RSSI translation, crypto key type selection, channel conversion, stream counting, transmit power update, and hardware key cache initialization.

## Important APIs/Data Structures
- Exported APIs: `ath9k_cmn_rx_accept()`, `ath9k_cmn_rx_skb_postprocess()`, `ath9k_cmn_process_rate()`, `ath9k_cmn_process_rssi()`, `ath9k_cmn_get_hw_crypto_keytype()`, `ath9k_cmn_get_channel()`, `ath9k_cmn_count_streams()`, `ath9k_cmn_update_txpow()`, and `ath9k_cmn_init_crypto()`.
- Works with `struct ath_common`, `struct ath_hw`, `struct ath_rx_status`, `struct ieee80211_rx_status`, `struct sk_buff`, and `struct ath9k_channel`.
- Uses common key bitmaps such as `keymap`, `tkip_keymap`, and `ccmp_keymap`.

## Control Flow
- RX acceptance validates descriptor status, treats keymiss carefully for CCMP pairwise keys, marks decrypt/MIC/FCS errors, optionally permits monitor FCS-failed frames, and rejects unsupported hardware errors.
- RX postprocess removes hardware MAC padding, marks decrypted frames based on key index or IV-derived keyid, and forces software decrypt for management frames when configured.
- Rate processing maps HT hardware rates directly and legacy hardware rate codes through the current band rate table.
- RSSI processing skips invalid aggregate subframes, fills chain signal data, updates beacon RSSI LPF for ANI, and computes dBm signal from noise plus RSSI.
- Channel conversion updates internal ath9k channel flags from cfg80211 chandef width/band.
- Crypto initialization sizes and clears the hardware key cache and sets MIC capability flags.

## Dependencies
- Depends on Linux module/export APIs, mac80211 RX/TX metadata, `common.h`, hardware rate/channel macros, regulatory power helpers, and ath key cache helpers.

## Integration Points
- RX path callers rely on these helpers before passing SKBs to mac80211.
- `channel.c` uses `ath9k_cmn_get_channel()` during channel reset.
- `common-init.c` uses `ath9k_cmn_count_streams()` for HT MCS construction.
- TX setup uses crypto key type selection and TX power update helpers.

## Risks
- RX error filtering directly affects security and packet delivery; keymiss/MIC exceptions must remain precise.
- Padding removal assumes even-length 802.11 headers and can corrupt SKBs if length checks regress.
- Rate mapping depends on current channel band and populated rate tables.
- RSSI chain indexing maps active hardware chains into mac80211 chain slots; chainmask mistakes produce wrong signal reports.

## Test/Build Signals
- Build validates exported common module symbols.
- Runtime signals include RX decrypt/MIC/FCS behavior, reported rates/RSSI, valid channel flags after chandef changes, and hardware key cache initialization.
