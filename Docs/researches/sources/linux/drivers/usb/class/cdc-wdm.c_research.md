# Research: sources/linux/drivers/usb/class/cdc-wdm.c

## Purpose
This file implements the USB CDC WDM driver for Wireless Device Management control channels. It exposes management traffic through `/dev/cdc-wdm*` character devices and can also register a WWAN control port for protocols such as MBIM or QMI when a subdriver supplies a known port type.

## Important APIs/Data Structures
- `struct wdm_device` holds command, response, and interrupt URBs; user and device buffers; control requests; USB interface pointer; locks; wait queue; work items; status flags; message lengths; open count; optional power-management callback; and optional WWAN port state.
- `wdm_fops` implements read, write, fsync, flush, open, release, poll, and ioctl.
- `wdm_class` registers `cdc-wdm%d` USB class devices with minor base 176.
- `wdm_ids[]` matches CDC communication interfaces with subclass DMM.
- `usb_cdc_wdm_register()` lets another USB driver create a WDM subdriver on an interface without binding this driver as the primary owner.
- Flag bits such as `WDM_IN_USE`, `WDM_READ`, `WDM_RESPONDING`, `WDM_DISCONNECTING`, `WDM_SUSPENDING`, `WDM_RESETTING`, `WDM_OVERFLOW`, and `WDM_WWAN_IN_USE` coordinate transfer state.

## Control Flow
Probe parses CDC descriptors, obtains `wMaxCommand` from the DMM descriptor or defaults to 256 bytes, validates that the interface has one interrupt IN endpoint, and calls `wdm_create()`. Creation allocates `struct wdm_device`, URBs, control requests, buffers, work items, list linkage, the USB class device, and optional WWAN port.

Userspace open locates the device by minor, rejects concurrent WWAN use, takes a runtime PM reference, submits the interrupt URB on the first open, and enables remote wakeup through `manage_power()`. Writes copy a userspace command, wait for the previous command to complete, fill a class control URB for `SEND_ENCAPSULATED_COMMAND`, submit it, and clear `WDM_IN_USE` in the output callback. Interrupt notifications are handled by `wdm_int_callback()`, which reacts to `RESPONSE_AVAILABLE` by submitting a response control URB or scheduling recovery work. Response completion appends data to the userspace buffer, handles overflow/errors, wakes readers, or forwards packets to WWAN mode.

Reads wait for `WDM_READ`, copy buffered response bytes to userspace, compact the remaining buffer, and call `service_outstanding_interrupt()` when all buffered data has been consumed. Poll reports readable, writable, error, and hangup states. Flush/fsync wait for an outstanding command response with infinite or bounded timeout.

Disconnect deregisters the class device, deinitializes WWAN, sets disconnect/read flags, wakes waiters, poisons URBs, cancels work, removes list linkage, and either frees immediately or defers cleanup until open files close. Suspend blocks autosuspend if command/response transfer is active, otherwise poisons URBs and cancels work. Resume and post-reset resubmit the interrupt URB when needed.

## Dependencies
- Linux USB core, CDC parser, character-device class registration, poll/ioctl/uaccess helpers, workqueues, wait queues, spinlocks, mutexes, runtime PM, and optional WWAN core.
- Public exported subdriver API is declared by `linux/usb/cdc-wdm.h`.
- CDC encapsulated-command control requests and response-available notifications define the protocol.

## Integration Points
- Provides legacy `/dev/cdc-wdm*` access for modem-management userspace.
- Optional WWAN integration creates a `wwan_port` and prevents simultaneous legacy chardev use.
- Can be used as a subdriver by another USB network/modem driver through `usb_cdc_wdm_register()`, with the parent driver forwarding PM/reset/disconnect callbacks.
- Uses a caller-provided `manage_power()` hook for subdriver mode and a default implementation for direct binding.

## Risks
- Response notifications and reads are decoupled by `resp_count`; races here can lose notifications or submit duplicate response URBs.
- Buffer overflow sets `WDM_OVERFLOW` and discards further data until userspace observes `-ENOBUFS`.
- The same command URB is used by legacy writes and WWAN TX, so mutual exclusion through `WDM_WWAN_IN_USE` and open counts is critical.
- Disconnect can defer cleanup while file descriptors remain open; callbacks must not dereference invalid interfaces after list removal.
- Autosuspend must reject active command/response transfers or the device can lose management messages.

## Test/Build Signals
- Build coverage includes `CONFIG_USB_WDM` and optional `CONFIG_WWAN`.
- Runtime signals include `/dev/cdc-wdm*` creation, command writes, response-available notification handling, blocking and nonblocking reads, poll behavior, ioctl `IOCTL_WDM_MAX_COMMAND`, fsync/flush behavior, overflow handling, stall recovery, suspend/resume, reset, and unplug while open.
- Subdriver tests should call `usb_cdc_wdm_register()` and forward disconnect/PM/reset callbacks as documented.
