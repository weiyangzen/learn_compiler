# Research: sources/linux/drivers/net/wireless/zydas/zd1211rw/zd_usb.h

## Purpose
`zd_usb.h` defines the USB transport contract for the ZD1211RW driver. It describes device types, endpoints, request IDs, USB register/RF request wire formats, interrupt payload formats, RX/TX state containers, and public USB helper APIs.

## Important APIs and Data Structures
Important enums define `DEVICE_ZD1211`, `DEVICE_ZD1211B`, `DEVICE_INSTALLER`, endpoint indexes, maximum transfer sizes, and vendor request IDs. Packed USB structures include `struct usb_req_read_regs`, `struct reg_data`, `struct usb_req_write_regs`, `struct usb_req_rfwrite`, `struct usb_int_header`, `struct usb_int_regs`, and `struct usb_int_retry_fail`. Runtime state is split into `struct zd_usb_interrupt`, `struct zd_usb_rx`, `struct zd_usb_tx`, and top-level `struct zd_usb`.

## Control Flow
The header encodes the expected transport flow: register reads issue `USB_REQ_READ_REGS` and wait for an interrupt payload; register writes issue `USB_REQ_WRITE_REGS`; RF writes serialize bit values using CR203-derived templates; RX uses multiple bulk URBs; TX uses submitted URB anchors and queue thresholds. Inline helpers convert between USB interface, USB device, `ieee80211_hw`, and local private state.

## Dependencies
It includes Linux completion, netdevice, spinlock, sk_buff, and USB headers, plus `zd_def.h` for `zd_addr_t`. Implementations also rely on mac80211 types through conversion helpers.

## Integration Points
`zd_chip.h` embeds `struct zd_usb` and exposes register helpers that delegate to this layer. `zd_usb.c` implements every declared API. `zd_mac.c` relies on the USB layer for TX submission, RX delivery, and interrupt callbacks.

## Risks
Buffer size constants are part of the wire protocol and stack allocation assumptions. `usb->req_buf[64]` is used for both register and RF requests with `BUILD_BUG_ON` checks in implementation; increasing counts without resizing is unsafe. The TX high/low watermarks directly control mac80211 queue stop/wake behavior.

## Test/Build Signals
Build checks should validate packed request sizes, inline conversion helpers, and all public prototypes. Runtime validation should cover interrupt read-register completion, batched writes, RF writes at min/max bit counts, RX idle reset work, TX queue stop/wake, and teardown of anchors/URBs.
