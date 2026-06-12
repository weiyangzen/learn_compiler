# Research: sources/linux/drivers/net/wireless/realtek/rtw89/usb.h

## Purpose
This header defines USB transport constants, chip-specific USB register metadata, private USB state, RX/TX control blocks, and the exported probe/disconnect entry points for rtw89 USB devices.

## Important APIs/Data Structures
Constants define vendor request IDs/types, RX buffer sizes, RX/TX queue limits, endpoint limits, RX aggregation registers, and maximum TX URBs per channel. `struct rtw89_usb_info` provides chip-specific register addresses and DMA-channel-to-bulkout mapping. `struct rtw89_usb_rx_ctrl_block` and `struct rtw89_usb_tx_ctrl_block` carry callback context. `struct rtw89_usb` owns the USB device, vendor request buffer, endpoint pipes, RX workqueue/queues/control blocks, TX queues, inflight counters, and submitted-URB anchor. `rtw89_usb_priv()` casts `rtwdev->priv`.

## Control Flow
The header has no runtime flow, but it shapes the transport lifecycle implemented in `usb.c`: probe allocates `struct rtw89_usb`, parse fills pipes, TX/RX paths use queues and control blocks, and disconnect tears everything down.

## Dependencies
The header includes `txrx.h` because USB queue/channel values and descriptor concepts are shared with TX/RX code. It relies on kernel USB, SKB, URB, workqueue, atomic, and anchor types via surrounding includes in implementation units.

## Integration Points
Chip-specific USB front-end modules pass `struct rtw89_usb_info` through driver info. Generic rtw89 core reaches USB behavior through `rtw89_hci_ops`, while external USB driver glue calls `rtw89_usb_probe()` and `rtw89_usb_disconnect()`.

## Risks
The `bulkout_id` mapping must match both chip DMA channel numbering and parsed endpoint order. RX buffer sizing and alignment constants control aggregate parsing in `usb.c`; inconsistent values would cause truncated or misaligned RX frames. The private cast assumes `rtwdev` was allocated with USB private storage.

## Test/Build Signals
Compilation validates structure users and exported prototypes. Runtime validation comes from successful probe with expected endpoints, correct RX aggregate alignment for each chip info instance, and no per-channel TX inflight saturation under normal traffic.
