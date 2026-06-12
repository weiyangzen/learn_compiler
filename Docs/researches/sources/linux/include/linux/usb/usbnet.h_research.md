# Research: sources/linux/include/linux/usb/usbnet.h

## Purpose
Defines the shared core interface for USB networking minidrivers. It supplies the `usbnet` runtime state container, minidriver callbacks, framing flags, queue metadata, CDC helpers, and standard netdevice/USB lifecycle entry points.

## Important APIs/Data Structures
Key structures are `usbnet`, `driver_info`, `cdc_state`, and `skb_data`. Public APIs cover probe/suspend/resume/disconnect, vendor control transfers, CDC binding/status helpers, netdevice open/stop/xmit/MTU operations, endpoint discovery, RX pause/resume, link and ethtool helpers, runtime power management, status URB control, and queue sizing.

## Control Flow
A minidriver fills `driver_info` and delegates probe to usbnet. The core discovers endpoints, initializes queues and netdevice state, calls minidriver bind/reset/fixup hooks, submits RX/TX URBs, handles deferred events through work items, updates link status, and tears down queues on stop or disconnect.

## Dependencies
Includes MII, netdevice, skbuff, USB, types, and spinlock headers. It depends on USB core, networking core, URB anchoring, workqueues, MII/ethtool, and CDC descriptor definitions.

## Integration Points
Used by many USB Ethernet, WLAN, WWAN, RNDIS, CDC Ethernet, and vendor-specific drivers that reuse common USB networking machinery while supplying framing and chip-specific behavior.

## Risks
Queue and event flags are concurrency-sensitive across URB completions, workqueues, PM, disconnect, and netdevice operations. Minidriver fixups must preserve SKB ownership and stats. Runtime PM and `EVENT_UNPLUG` handling are critical to avoid use-after-free during removal.

## Test/Build Signals
Build signals are usbnet core and minidriver compilation. Runtime tests should include hot-unplug, suspend/resume, link-change interrupts, control command paths, RX pause/resume, multi-packet framing, ZLP requirements, and netdevice traffic under stress.
