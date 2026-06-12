# Research: sources/linux/drivers/net/usb/plusb.c

## Purpose
This file implements a small usbnet minidriver for Prolific PL-2301/PL-2302/PL-25A1/PL-27A1 USB host-to-host link cables and compatible rebranded devices. It provides the Prolific-specific reset/handshake request and a USB ID table while relying on generic usbnet for networking behavior.

## Important APIs/Data Structures
The file defines Prolific QuickLink feature/status bits such as `PL_S_EN`, `PL_RESET_OUT`, `PL_RESET_IN`, and `PL_PEER_E`. Vendor request helpers are `pl_vendor_req` and `pl_set_QuickLink_features`. The only chip callback is `pl_reset`, referenced from `prolific_info`.

`prolific_info` is the usbnet `struct driver_info`, setting a point-to-point device, disabling `usb_set_interface()` through `FLAG_NO_SETINT`, and wiring reset. The USB ID table covers Prolific, Belkin, National Instruments, and PL-27A1-compatible cables.

## Control Flow
During usbnet probe, matching devices use `prolific_info`. usbnet calls `pl_reset`, which sends a vendor request enabling suspend and resetting IN/OUT pipes while marking peer existence. The reset helper logs failures but always returns zero because some units reject the request even though they can still function. All open/stop/TX/RX/suspend/resume behavior is delegated to usbnet.

## Dependencies
The driver depends on usbnet core, USB vendor write control messages, netdevice/module infrastructure, and generic point-to-point USB Ethernet behavior.

## Integration Points
The USB driver registers as `plusb` and delegates probe, disconnect, suspend, and resume to usbnet. Its `driver_info` flags tell usbnet to operate as a point-to-point link and avoid setting the interface on devices known to fail that request.

## Risks
The hardware handshake is documented as weak and the reset request is intentionally best-effort, so peer reconnection and heavy-load stability may be poor. Because reset errors are ignored for compatibility, real control-transfer failures can be hidden. The file has no custom framing or link-status validation; any device-specific transfer quirks must be handled by usbnet defaults.

## Test/Build Signals
Build requires usbnet. Runtime tests should cover each USB ID family, probe with devices that accept and reject the reset request, point-to-point traffic in both directions, unplug/replug behavior on both cable ends, suspend/resume, and compatibility with devices that fail `usb_set_interface()`.
