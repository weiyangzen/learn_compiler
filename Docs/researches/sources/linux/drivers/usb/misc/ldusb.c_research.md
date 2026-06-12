# Research: sources/linux/drivers/usb/misc/ldusb.c

## Purpose
This file implements a generic USB character driver for LD Didactic report-based devices and similar raw interrupt-in/out HID-like devices. It exposes raw interrupt reports through read, write, and poll without using HID report parsing.

## Important APIs/data structures
`struct ld_usb` stores the USB interface, disconnect/open state, ring buffer, wait queues, interrupt-in and interrupt-out URBs, endpoint descriptors, endpoint sizes, interval choices, busy/running flags, and a spinlock protecting ring-buffer indices.

Important functions include `ld_usb_probe()`, `ld_usb_disconnect()`, `ld_usb_open()`, `ld_usb_release()`, `ld_usb_read()`, `ld_usb_write()`, `ld_usb_poll()`, `ld_usb_interrupt_in_callback()`, `ld_usb_interrupt_out_callback()`, and `ld_usb_abort_transfers()`.

## Control flow
Probe allocates state, applies an old-firmware workaround for selected devices, finds an interrupt-in endpoint, optionally finds an interrupt-out endpoint, allocates ring and transfer buffers, creates URBs, computes polling intervals, and registers a USB class minor `ldusb%d`.

Open is exclusive. It resets ring indices, fills and submits the interrupt-in URB, and stores the state in `file->private_data`. The input callback stores each completed report as a length followed by payload in the ring buffer and resubmits unless overflow occurs. `read()` blocks or returns `-EAGAIN` until ring data is available, copies one report, advances the tail, and restarts the input URB after overflow. `write()` waits for any previous output, copies userspace data into the output buffer, and submits an interrupt-out URB or falls back to HID SET_REPORT over control endpoint if no interrupt-out endpoint exists.

## Dependencies
The file depends on USB core, USB class-device registration, wait queues, mutexes, spinlocks, poll support, uaccess helpers, and module parameters controlling buffer sizes and interrupt intervals.

## Integration points
Userspace interacts through `/dev/ldusb%d` with read/write/poll. The USB ID table binds many LD Didactic devices. Devices without interrupt-out endpoints integrate through class control request `HID_REQ_SET_REPORT` behavior.

## Risks
Ring overflow stops input resubmission until userspace drains one report; consumers must read promptly. Module parameters can create memory pressure or alter timing behavior. The write path truncates writes larger than `write_buffer_size * endpoint_size` and warns rather than failing. Disconnect uses poisoned URBs and defers freeing while open, so lifetime handling depends on `open_count`.

## Test/build signals
Build signals include module parameters, the long USB ID table, class driver registration, and `module_usb_driver()`. Runtime signals include minor creation, exclusive open, continuous interrupt-in polling, ring overflow recovery, interrupt-out and control-fallback writes, poll readiness, and safe unplug while a file is open.
