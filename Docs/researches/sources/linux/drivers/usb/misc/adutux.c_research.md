# Research: sources/linux/drivers/usb/misc/adutux.c

## Purpose
Implements a USB character driver for Ontrak ADU devices. It exposes interrupt IN/OUT transfers through `/dev/usb/adutux%d`, providing single-open read/write access to device reports.

## Important APIs/Data Structures
`struct adu_device` owns the USB device/interface, minor, serial number, open/disconnect state, primary/secondary read buffers, interrupt URBs/buffers/endpoints, wait queues, spinlock, and mutex. File operations are `adu_open()`, `adu_release()`, `adu_read()`, and `adu_write()`. USB lifecycle is `adu_probe()` and `adu_disconnect()`. URB callbacks are `adu_interrupt_in_callback()` and `adu_interrupt_out_callback()`.

## Control Flow
Probe allocates device state, finds interrupt IN/OUT endpoints, allocates buffers and URBs, reads the serial string, stores interface data, registers the USB class device, and reports the attached node. Open enforces single-open under `adutux_mutex`, resets read state, primes the interrupt IN URB, and marks OUT idle. Reads drain the secondary buffer, swap in primary data filled by the IN callback, submit/wait for interrupt IN URBs as needed, and honor timeouts/signals. Writes wait for any outstanding OUT URB, copy one endpoint-sized chunk from userspace, submit the interrupt OUT URB, and repeat. Disconnect deregisters the class device, poisons URBs, marks disconnected, and either frees immediately or defers until release.

## Dependencies
Depends on USB core/class-device APIs, interrupt endpoints, URBs, wait queues, spinlocks, mutexes, user-copy helpers, and `CONFIG_USB_DYNAMIC_MINORS` for minor-base behavior.

## Integration Points
USB matching covers several Ontrak ADU product IDs. Userspace integrates through the registered `/dev/usb/adutux%d` node. The USB core manages lifetime through interface data, while open files keep the device state alive until final release after disconnect.

## Risks
The driver is single-open and uses a three-lock scheme; changing locking can race callbacks, disconnect, and user read/write paths. Read buffering uses fixed four-packet primary/secondary buffers and drops data on overflow. Write waits can time out while an OUT URB is still pending, and disconnect must avoid freeing state while a file is open.

## Test/Build Signals
Build signals include file operation and USB class driver registration compatibility. Runtime signals include endpoint discovery failures, serial-number read failure, `/dev/usb/adutux%d` creation, read/write timeout behavior, callback debug data, and safe unplug during open file use.
