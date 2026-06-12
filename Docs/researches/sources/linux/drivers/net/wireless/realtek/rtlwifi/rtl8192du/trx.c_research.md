# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192du/trx.c

## Purpose
This file implements RTL8192DU USB transmit descriptor setup, TX queue-to-endpoint mapping, and minimal TX aggregation/post-cleanup hooks. It adapts mac80211 TX metadata into RTL8192D descriptor fields and maps mac80211 queues to hardware USB endpoints.

## Important APIs/Data Structures
- Public hooks: `rtl92du_tx_fill_desc()`, `rtl92du_endpoint_mapping()`, `rtl92du_mq_to_hwq()`, `rtl92du_tx_aggregate_hdl()`, `rtl92du_tx_cleanup()`, and `rtl92du_tx_post_hdl()`.
- Descriptor helpers include `_rtl92du_hwq_to_descq()` and `_rtl92du_tx_desc_checksum()`.
- Endpoint helpers include `_rtl92du_config_out_ep()`, one/two/three output endpoint mapping helpers, and `_rtl92du_out_ep_mapping()`.
- Uses `struct rtl_tcb_desc`, `struct rtl_usb`, `struct rtl_ep_map`, `struct ieee80211_tx_info`, `struct ieee80211_sta`, and `struct sk_buff`.

## Control Flow
TX aggregation currently dequeues one skb from the aggregation list, and cleanup/post handlers are no-ops or success stubs. The main TX path is `rtl92du_tx_fill_desc()`: it obtains a TCB descriptor, pushes the RTL TX header, zeros it, writes packet length/offset/rate fields, clamps 5 GHz CCK rates to OFDM, configures AMPDU/RTS/CTS, bandwidth/subcarrier, security type, QoS/RDG flags, rate IDs, sequence number, multicast/broadcast flags, ownership bits, and finally descriptor checksum.

Endpoint mapping first reads or normalizes the number of outbound pipes in `_rtl92du_config_out_ep()`, validates the simple one-out/one-in case, then assigns each hardware TX queue to a USB endpoint based on one, two, or three output pipes. `rtl92du_mq_to_hwq()` maps beacon and management frames specially before mapping mac80211 AC indices to VO/VI/BE/BK queues.

## Dependencies
- Includes rtlwifi Wi-Fi/base/USB headers, RTL8192D register/definition/TRX common headers, and local `trx.h`.
- Depends on descriptor setter macros from common TRX headers plus local setters in `trx.h`.
- Uses mac80211 helpers such as frame-type checks, TID extraction, address checks, and TX rate flags.

## Integration Points
- `sw.c` wires TX functions into `rtl_hal_ops` and `rtl_hal_usbint_cfg`.
- Descriptor fields must match the RX/TX common definitions used by the RTL8192D hardware.
- Endpoint mapping feeds the rtlwifi USB layer's `rtl_usb` endpoint map.

## Risks
- Descriptor field programming is dense and hardware-specific; wrong bit placement can break TX silently.
- The function mutates `tcb_desc->hw_rate` and `tcb_desc->rts_rate` to avoid CCK on 5 GHz, which may surprise callers if reused.
- AMPDU handling forces RTS settings, so aggregation behavior depends on station aggregation state and mac80211 flags aligning.
- Endpoint mapping trusts `out_eps[]` layout and hardware pipe counts; inconsistent USB descriptors can produce invalid queue routing.

## Test/Build Signals
- Build signal: descriptor setter macros and queue constants must resolve from local/common headers.
- Runtime signals include successful TX for data, management, beacon, multicast/broadcast, encrypted, and AMPDU frames.
- USB endpoint validation should cover devices exposing one, two, and three outbound endpoints.
