# Research: sources/linux/drivers/net/wireless/realtek/rtw88/usb.c

## Purpose
This file implements the rtw88 USB HCI transport: vendor register IO, firmware page writes, endpoint parsing, TX aggregation and status handling, RX URB submission and packet parsing, RX aggregation configuration, USB2/USB3 switching, USB PHY parameter programming, probe/disconnect, and the USB `rtw_hci_ops` table.

## Important APIs/Data Structures
- `rtw_usb_ops` supplies HCI callbacks for TX write/kick, register read/write, firmware page write, reserved-page/H2C writes, interface config, and dynamic RX aggregation.
- `rtw_usb_probe()` and `rtw_usb_disconnect()` are exported for chip USB glue modules.
- `struct rtw_usb` stores USB device, endpoint maps, qsel-to-endpoint map, workqueues, TX/RX queues, RX control blocks, and vendor-control scratch buffers.
- `struct rtw_usb_txcb` groups SKBs awaiting TX completion/status for one URB submission.
- Module parameter `switch_usb_mode` controls automatic switching to USB 3 mode when supported.

## Control Flow
Probe allocates `ieee80211_hw`, installs USB HCI ops/type, allocates RX URBs, initializes core, parses endpoints and qsel mappings, initializes TX/RX workqueues, sets up chip info, applies USB PHY parameters, optionally requests USB3 mode by causing reconnect, registers hardware, and submits RX URBs. Register access uses vendor control messages with a rotating scratch buffer and a security workaround for certain chips. TX pushes descriptors onto endpoint queues, aggregates compatible SKBs up to buffer/count limits, submits a bulk URB, then reports ACK/status or queues TX-report tracking on completion. RX preallocates/resubmits bulk URBs, moves completed buffers to a workqueue, parses possibly aggregated descriptors, dispatches C2H commands or mac80211 RX frames, and recycles buffers.

## Dependencies
The file depends on Linux USB APIs, mac80211, rtw88 core/debug/mac/reg/tx/rx/fw/ps helpers, chip endpoint/RQPN tables, chip interface PHY tables, and USB-specific register definitions from `usb.h`.

## Integration Points
Chip USB modules call `rtw_usb_probe()` and `rtw_usb_disconnect()`. Common rtw88 code reaches USB through `rtw_hci_ops`. RX parsing integrates with `rx.c`; TX descriptor and status handling integrates with `tx.c`; 88xxA power code also uses USB private state for speed-specific behavior.

## Risks
Endpoint parsing and qsel mapping must match each device descriptor and RQPN table. TX aggregation owns multiple SKBs through one completion callback; allocation or submit failures can affect status reporting and queue progress. RX URB resubmission must handle disconnect and memory pressure without losing buffers. USB3 mode switching intentionally skips hardware registration after requesting reconnect. Vendor control failures are rate-limited but can indicate device removal or transport failure.

## Test/Build Signals
Signals include successful probe on USB devices with 1-4 bulk OUT endpoints, stable register IO and firmware download, USB2/USB3 behavior with `switch_usb_mode`, RX URB recycling under traffic, TX aggregation and status completion, clean disconnect/reset, and no endpoint overflow or qsel mapping errors.
