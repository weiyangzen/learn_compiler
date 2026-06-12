# Research: sources/linux/drivers/net/wireless/realtek/rtw88/usb.h

## Purpose
This header defines USB transport constants, vendor command values, endpoint/queue sizes, USB private data structures, SKB driver-data accessors, and exported USB probe/disconnect APIs for rtw88.

## Important APIs/Data Structures
- Constants define firmware address bounds, vendor request size/count, control request values, bulk/interrupt endpoint bases, TX/RX buffer sizes, RX aggregation defaults, RX control-block counts, endpoint count, and Realtek vendor ID.
- `struct rx_usb_ctrl_block` tracks an RX URB and SKB.
- `struct rtw_usb_tx_data` stores a TX report sequence number in mac80211 status driver data.
- `struct rtw_usb` holds USB device state, endpoint maps, workqueues, TX/RX queues, and RX control blocks.
- `rtw_get_usb_priv()` casts `rtwdev->priv` to `struct rtw_usb`; `rtw_usb_get_tx_data()` validates and returns per-SKB USB TX data.

## Control Flow
There is no standalone flow besides inline accessors. `usb.c` uses these constants and structures to allocate buffers, submit URBs, and map qsel values to endpoints.

## Dependencies
The header relies on Linux USB/SKB/mac80211 types, rtw88 `struct rtw_dev`, and `IEEE80211_SKB_CB`. It expects `rtwdev->priv` layout to place `struct rtw_usb` immediately after `struct rtw_dev` as allocated in USB probe.

## Integration Points
USB chip glue includes this header for `rtw_usb_probe()` and `rtw_usb_disconnect()`. Common/chip code uses `rtw_get_usb_priv()` for USB-specific state such as device speed.

## Risks
Buffer-size constants directly constrain aggregation and RX maximum frame handling. `rtw_usb_get_tx_data()` depends on mac80211 driver-data storage being large enough; the `BUILD_BUG_ON` catches compile-time overflow. Wrong endpoint counts or queue-entry constants can break endpoint parsing.

## Test/Build Signals
Signals include successful compile-time driver-data size checks, endpoint parsing across devices, no RX buffer overrun warnings, and correct USB TX report sequence preservation.
