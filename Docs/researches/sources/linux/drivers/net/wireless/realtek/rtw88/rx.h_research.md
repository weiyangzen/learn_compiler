# Research: sources/linux/drivers/net/wireless/realtek/rtw88/rx.h

## Purpose
This header defines the common RX descriptor format and bit masks for rtw88, plus declarations for RX accounting, descriptor parsing, and frequency correction helpers.

## Important APIs/Data Structures
- `enum rtw_rx_desc_enc` defines descriptor encryption encodings: none, WEP40, TKIP variants, AES, and WEP104.
- `struct rtw_rx_desc` is the packed six-word RX descriptor consumed by `rx.c`.
- `RTW_RX_DESC_W*` masks define packet length, CRC/ICV errors, driver-info size, encryption type, shift, PHY status, software decrypt, MAC ID, C2H flag, PPDU count, rate, bandwidth, and TSF low.
- `rtw_update_rx_freq_for_invalid()` is an inline guard that calls IE-based frequency correction only when `pkt_stat->channel_invalid` is set.

## Control Flow
There is no standalone control flow beyond the inline invalid-channel helper. The descriptor masks drive `rtw_rx_query_rx_desc()` decoding in `rx.c`.

## Dependencies
The header relies on Linux bit macros and rtw88/mac80211 types declared elsewhere, including `struct rtw_dev`, `struct rtw_rx_pkt_stat`, `struct ieee80211_rx_status`, and `struct sk_buff`.

## Integration Points
Transport implementations include this header to parse RX descriptors and decide whether packets are firmware C2H or 802.11 frames. Chip-specific PHY status parsers depend on fields populated through these masks.

## Risks
The packed descriptor layout and masks are hardware ABI; any mismatch breaks all transports. `drv_info_sz` is encoded in 8-byte units in the implementation, so users must not treat the raw field as bytes without conversion.

## Test/Build Signals
Build signals are type/prototype consistency with `rx.c`. Runtime signals include correct RX packet length handling, CRC/decryption flags, C2H detection, rate/bandwidth reporting, and TSF propagation to mac80211.
