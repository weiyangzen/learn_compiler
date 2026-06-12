# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt2x00usb.h

## Purpose
`rt2x00usb.h` declares the USB transport contract for rt2x00 devices. It defines USB vendor request constants, timeout/cache sizes, device mode offsets, inline register/EEPROM access wrappers, per-entry USB private data, queue operation prototypes, lifecycle helpers, and USB driver probe/PM hooks.

## Important APIs/Data Structures
- Request constants include `USB_VENDOR_REQUEST_IN`, `USB_VENDOR_REQUEST_OUT`, and `enum rt2x00usb_vendor_request` values for device mode, single/multi register access, EEPROM, LED, and RX control.
- `enum rt2x00usb_mode_offset` names firmware, sleep, wakeup, reset, unplug, and autorun mode offsets.
- Inline helpers wrap EEPROM reads and 32-bit register read/write/multiread/multiwrite operations around buffered vendor requests.
- `struct queue_entry_priv_usb` stores the main URB for a queue entry.
- `struct queue_entry_priv_usb_bcn` extends the same first field with guardian-byte data and a guardian URB for beacon-specific hardware needs.
- Declared functions cover busy polling, async register reads, radio disable, queue kick/flush/watchdog, entry clearing, initialize/uninitialize, probe/disconnect, and suspend/resume.

## Control Flow
The header's inline register access paths format little-endian 32-bit values and call the buffered vendor-request functions. Lock-suffixed helpers assume `csr_mutex` is already held and route to `rt2x00usb_vendor_req_buff_lock()`. Non-inline control flow is implemented in `rt2x00usb.c`.

## Dependencies
It depends on `<linux/usb.h>`, rt2x00 core types, queue types, and field descriptors from the include stack. The `to_usb_device_intf()` helper assumes `rt2x00dev->dev` references a USB interface device.

## Integration Points
USB chip drivers include this header for register access, EEPROM loading, mode changes, queue private sizes, and lifecycle hooks. Generic queue allocation must set `queue->priv_size` to one of the USB private structures before `rt2x00usb_initialize()` allocates URBs.

## Risks
Buffered register helpers do not return errors to callers for inline read/write paths; failures may surface only through logged vendor-request errors or device-present state changes. Multiword register transfers are limited internally by `CSR_CACHE_SIZE`. The beacon private structure depends on its first field matching `queue_entry_priv_usb` exactly.

## Test/Build Signals
Build signals include USB chip drivers compiling with the inline wrappers and correct private-structure sizes. Runtime signals include valid EEPROM reads, stable register access through the CSR cache, successful async read callbacks, correctly assigned bulk endpoints, and optional beacon guardian URBs only for devices advertising that capability.
