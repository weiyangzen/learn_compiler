# Research: sources/linux/sound/usb/usx2y/usb_stream.h

## Purpose
This header defines the kernel-side wrapper and public kernel API for the USB stream engine implemented in `usb_stream.c`.

## Important APIs/Data Structures
`struct usb_stream_kernel` holds the shared `struct usb_stream`, USB device, write page, URB arrays, idle/completed URB pointers, synchronization counters, wait queue, playback phase fields, and Q16.16 frequency value. The exported APIs allocate, free, start, and stop a stream.

## Control Flow
The header has no runtime flow. It defines the object passed through stream creation, startup, completion callbacks, and shutdown. `usb_stream_new()` initializes fields and URBs, `usb_stream_start()` begins synchronized transfer, and `usb_stream_stop()` kills URBs and marks the stream stopped.

## Dependencies
It includes `uapi/sound/usb_stream.h` for the shared userspace-visible layout and relies on Linux USB and waitqueue types being available through implementation includes.

## Integration Points
Drivers that need this streaming model include the header, allocate a `struct usb_stream_kernel`, and call the four APIs around their PCM or hwdep lifecycle. Userspace-visible state is carried by the UAPI `struct usb_stream`.

## Risks
The header exposes internal URB pointers and state rather than an opaque handle, so callers can accidentally corrupt stream invariants. The fixed `USB_STREAM_NURBS` and `USB_STREAM_URBDEPTH` constants shape memory layout and timing assumptions.

## Test/Build Signals
Compile-time validation checks that UAPI and kernel structures are visible and that callers link to `usb_stream.c`. Runtime signals are successful stream allocation, start readiness, stop cleanup, and wait-queue period wakeups.
