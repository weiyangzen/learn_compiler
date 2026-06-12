# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/trx.c

## Purpose
This file implements RTL8192CU USB endpoint mapping, mac80211 queue mapping, RX descriptor processing, USB RX delivery, TX aggregation hooks, and USB TX descriptor filling.

## Important APIs/Data Structures
Public APIs include `rtl8192cu_endpoint_mapping`, `rtl8192cu_mq_to_hwq`, `rtl92cu_rx_query_desc`, `rtl8192cu_rx_hdl`, `rtl8192c_tx_cleanup`, `rtl8192c_tx_post_hdl`, `rtl8192c_tx_aggregate_hdl`, `rtl92cu_tx_fill_desc`, and `rtl92cu_tx_fill_cmddesc`. Important helpers include `configvertoutep`, `configvernoutep`, `oneoutepmapping`, `twooutepmapping`, `threeoutepmapping`, `_rtl8192cu_mq_to_descq`, `_rtl_rx_process`, `_rtl_fill_usb_tx_desc`, and `_rtl_tx_desc_checksum`.

## Control Flow
Endpoint setup reads USB endpoint capability registers, validates detected endpoint count, chooses high/normal/low queue selection, and maps rtlwifi TX queues to USB bulk endpoints. RX flow decodes descriptor fields, fills mac80211 RX status, optionally translates PHY status, strips descriptor/driver-info bytes, logs frame type, and hands the skb to `ieee80211_rx`. TX flow prepends the USB TX header, fills descriptor fields from `rtl_tcb_desc`, AMPDU state, key cipher, bandwidth, power-save state, and queue selection, then sets ownership/segment bits and descriptor checksum.

## Dependencies
The file depends on rtlwifi USB, power-save, base, CU register/definition/PHY/RF/DM/MAC/TRX headers, and shared RTL8192C firmware definitions. It uses mac80211 frame helpers and skb queue mapping.

## Integration Points
`sw.c` registers endpoint mapping, queue mapping, RX handler, TX aggregate/cleanup/post handlers, and TX/RX descriptor callbacks. `hw.c` consumes endpoint selection during queue-page and priority initialization. `mac.c` provides RX PHY translation.

## Risks
USB endpoint mapping must match actual descriptors and chip generation; mismatches abort mapping or route traffic poorly. RX processing warns but continues on length inconsistency. Command TX descriptors differ from normal descriptors and must keep firmware queue/rate/pkt-id fields correct. Descriptor checksum covers the first 16 words and must be updated after all fields are set.

## Test/Build Signals
Runtime validation includes successful probe on one/two/three OUT endpoint devices, traffic across VO/VI/BE/BK/MGMT/BCN queues, RX frame delivery with RSSI, AMPDU TX, encrypted TX, and no descriptor checksum or endpoint mapping errors.
