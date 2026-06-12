# Research: sources/linux/sound/usb/usx2y/usb_stream.c

## Purpose
This file implements a generic-ish mmap-friendly USB isochronous streaming engine used by US-X2Y-style audio paths. It allocates shared read/write buffers, prepares paired input/output URBs, synchronizes capture and playback packet cadence, tracks periods, and exposes stream state through `struct usb_stream`.

## Important APIs/Data Structures
Public APIs are `usb_stream_new()`, `usb_stream_free()`, `usb_stream_start()`, and `usb_stream_stop()`. The kernel-private state is `struct usb_stream_kernel`; userspace/shared state is `struct usb_stream` from UAPI. Internal state includes in/out URB arrays, idle/completed URB slots, `iso_frame_balance`, `freqn`, packet rings, and split markers.

## Control Flow
`usb_stream_new()` computes packet counts from rate, speed, period frames, and frame size, allocates read/write memory, calculates Q16.16 USB rate, and initializes URBs. `usb_stream_start()` submits paired in/out URBs, retries if start frames differ, waits for synchronization, then switches completion callbacks from startup to idle mode. Capture and playback completions balance each other; when both sides complete a frame group, `stream_start()` or `stream_idle()` records input packets, prepares playback packet descriptors, submits the next URBs, updates period counters, and wakes waiters.

## Dependencies
It depends on Linux USB isochronous URB APIs, page allocation helpers, wait queues, and `uapi/sound/usb_stream.h`.

## Integration Points
The header exposes this engine to other USB audio code. It is separate from the older `usx2yhwdeppcm.c` mmap path but solves a similar synchronized capture/playback transport problem.

## Risks
The code has complex balance and split accounting with many assumptions about packet sizes and period boundaries. Startup waits and retries can fail if host controller scheduling differs. Buffer-size limits are manually checked, and state is shared with userspace through mmap-compatible structures.

## Test/Build Signals
Build requires UAPI structure compatibility. Runtime tests need full-speed and high-speed devices, start/stop loops, xrun paths, period wakeups, mmap readers/writers, and packet-size drift checks.
