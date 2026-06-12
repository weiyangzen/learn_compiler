# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/base.h

## Purpose
`base.h` declares the shared base-layer API implemented by `base.c` and defines constants/macros used by rtlwifi chip and bus drivers. It is the public internal contract for core initialization, TX/RX preparation, aggregation, power-save-sensitive packet detection, scan accounting, C2H command handling, and peer recognition.

## Important APIs/Data Structures
The `enum ap_peer` identifies AP/vendor interoperability classes such as Realtek, Broadcom, Ralink, Atheros, Cisco, Marvell, and unknown. Constants define TX descriptor/header sizing, maximum rates for HT/VHT capabilities, 802.11 header field offsets, listen interval, and max rate tries.

Frame helper macros set PS-Poll fields and 802.11 addresses. Descriptor macros `SET_TX_DESC_SPE_RPT` and `SET_TX_DESC_SW_DEFINE` write TX-report request and software sequence fields through `le32p_replace_bits`.

Declared functions cover core lifecycle (`rtl_init_core`, `rtl_deinit_core`, `rtl_init_rx_config`), rfkill, deferred work, action and management frame processing, rate mapping, TX report lifecycle, EDCA parameter calculation, scan list maintenance, AMPDU control, C2H enqueue/launch, TCB descriptor generation, SMPS action sending, IE lookup, peer recognition, TID-to-AC mapping, and scan operation backup/restore.

## Control Flow
The header establishes call boundaries rather than control flow. Driver probe paths call the initialization functions, TX paths call `rtl_get_tcb_desc` and optional TX-report helpers before adapter transmission, RX/action paths call frame-processing helpers, mac80211 AMPDU callbacks call aggregation helpers, firmware interrupt paths enqueue C2H messages, and shutdown paths call deferred-work and core deinitialization helpers.

## Dependencies
`base.h` assumes inclusion after type definitions for `struct ieee80211_hw`, `struct ieee80211_vif`, `struct ieee80211_sta`, `struct ieee80211_tx_queue_params`, `struct sk_buff`, `struct rtl_tcb_desc`, `struct rtlwifi_tx_info`, `struct rtl_priv`, and Realtek enums such as `enum wireless_mode`. Those are supplied by local rtlwifi headers and mac80211 headers in includers.

## Integration Points
This header is included by chip drivers, transport drivers, and Bluetooth coexistence precompiled headers. Its exported APIs connect chip-specific hardware operations to common mac80211 behavior, rate control, power save, scan tracking, and firmware event handling.

## Risks
Because this is an internal shared contract, changing a prototype or semantic expectation affects many chip modules. Descriptor macros use raw pointer arithmetic and assume descriptor layout compatibility; misuse can set the wrong word or bit. Constants such as `RTL_TX_DESC_SIZE`, `RTL_TX_HEADER_SIZE`, and max-rate definitions must stay aligned with hardware descriptors and mac80211 capability advertisement.

## Test/Build Signals
Build signals are broad: every rtlwifi chip module that includes `base.h` should compile after changes. Runtime signals are indirect and come from the implementations: successful TX descriptor creation, TX report ack handling, aggregation callbacks, C2H dispatch, and scan/power-save operation across supported devices.
