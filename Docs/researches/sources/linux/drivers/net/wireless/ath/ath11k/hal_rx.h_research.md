# Research: sources/linux/drivers/net/wireless/ath/ath11k/hal_rx.h

## Purpose
`hal_rx.h` declares RX HAL structures, bitfields, enums, and function prototypes used for REO status parsing, RX buffer release parsing, monitor-mode PPDU status extraction, and REO/RXDMA ring metadata handling. It is the public RX-side interface for the HAL implementation in `hal_rx.c`.

## Important APIs/Data Structures
`struct hal_rx_wbm_rel_info` is the parsed WBM RX release/error result with cookie, release source, push reason, error code, and first/last MSDU flags. RX monitor enums describe coding, guard interval, bandwidth, preamble, reception type, and parser status.

`struct hal_rx_user_status`, `struct hal_sw_mon_ring_entries`, and `struct hal_rx_mon_ppdu_info` are the main monitor output structures. They hold PPDU id/timestamps, counts, rate/MCS/NSS/BW, RSSI, radiotap HT/VHT/HE fields, RU/OFDMA/MU information, peer/TID details, sequence control, duration, status buffer cookies, and per-user statistics.

The header also defines packed TLV payload layouts for PPDU start, PPDU end user stats, HT/VHT/HE signal fields, RSSI legacy info, MPDU info variants for multiple SoCs, PPDU duration, and MSDU list metadata. Prototypes expose REO status parsing, REO process status, buffer address set/get, MSDU link helpers, REO/WBM error parsers, ring buffer physical-address extractors, and monitor status parsing.

## Control Flow
The expected RX flow is: hardware writes descriptors/TLVs, higher data-path code calls the appropriate helper declared here, and `hal_rx.c` fills normalized structures. REO status descriptors are parsed into `struct hal_reo_status`. WBM release descriptors are parsed into `struct hal_rx_wbm_rel_info`. Monitor status skbs are parsed into `struct hal_rx_mon_ppdu_info` until PPDU completion or buffer completion.

The packed signal structures and bit masks are consumed as TLV-specific parsing branches. The monitor parser accumulates fields across many TLVs into a single PPDU info object rather than treating each TLV independently.

## Dependencies
This header depends on HAL descriptor enums and structures, kernel integer/endian types, DMA address types, `sk_buff`, and bitfield macros. It references `struct ath11k_base`, WBM release enums, REO destination enums, and RX descriptor types provided by nearby headers.

## Integration Points
`hal_rx.c` implements the declarations in this header. Data path RX code uses the parsed release and PPDU structures to recycle buffers, account errors, drive monitor mode, and update reorder state. Hardware ops integrate through MPDU-info variants for IPQ8074, QCN9074, and WCN6855 layouts. Radiotap-facing fields in `hal_rx_mon_ppdu_info` connect low-level PHY TLVs to mac80211 monitor reporting.

## Risks
The monitor structures are large accumulation targets; stale fields can persist if callers reuse them without clearing. Some fields are SoC-specific, especially MPDU peer-id layouts. The header declares `ath11k_hal_reo_flush_cache_status()` twice, which is harmless for identical prototypes but signals copy/paste fragility. Bitfield definitions for HE/VHT/HT metadata must stay synchronized with hardware TLV formats and mac80211 radiotap expectations.

## Test/Build Signals
Compile signals include successful inclusion by RX data path and HAL implementation files. Runtime signals include correct monitor radiotap metadata, stable WBM release parsing, REO status callbacks, and valid buffer recycling. Focused validation should include monitor-mode capture, RX error paths, multiple hardware targets for MPDU peer-id variants, and 11ax MU/OFDMA frames that exercise the richer HE fields.
