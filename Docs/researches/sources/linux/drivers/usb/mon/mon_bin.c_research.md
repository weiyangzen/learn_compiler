# Research: sources/linux/drivers/usb/mon/mon_bin.c

## Purpose
This file implements the binary usbmon ABI exposed through `/dev/usbmonN`. It captures URB events into a per-open ring buffer suitable for efficient userspace tracing through read, ioctl, poll, and mmap workflows.

## Important APIs and Data Structures
`struct mon_bin_hdr` is the userspace-visible event header. `struct mon_reader_bin` owns the ring buffer state, page map, wait queue, fetch lock, mmap count, embedded monitor reader, and lost-event counter. `struct mon_bin_get`, `mon_bin_mfetch`, and `mon_bin_stats` define ioctl payloads. The file registers a `usbmon` class, one cdev range, and per-bus class devices.

## Control Flow
Open looks up the bus by minor, allocates a default ring, and registers submit/error/complete callbacks. Event callbacks allocate aligned packet space, fill a binary header, copy setup/data/ISO descriptors where available, shrink partial captures, update loss counters on overflow, and wake readers. Read streams one event header and payload. Ioctls query/resize the ring, fetch or flush events, retrieve full headers, and read/drop stats. Mmap maps ring pages on faults and switches allocation to contiguous event packets while active.

## Dependencies
The file depends on USB URB/endpoint helpers, character devices, device classes, poll, compat ioctl support, memory management, page allocation, scatterlists, timekeeping, and shared usbmon reader registration.

## Integration Points
`mon_main.c` calls `mon_bin_init()`, `mon_bin_add()`, and `mon_bin_del()` as monitor buses appear and disappear. Userspace decoders consume the documented usbmon binary ABI through `/dev/usbmon0` for all buses or `/dev/usbmonN` for one bus.

## Risks
Ring sizing is bounded but can still allocate up to 64 MiB per open file. Mmap prevents ring resize and requires non-wrapping packet placement with filler records. Data capture is truncated by ring size and transfer direction, and some scatterlist cases are marked unavailable to avoid unsafe access.

## Test and Build Signals
Build signals include successful cdev and class registration when `USB_MON` is enabled. Runtime signals include `/dev/usbmonN` device creation, poll readiness on traffic, correct ioctl behavior for `MON_IOCX_GET*`, `MON_IOCX_MFETCH`, stats/drop accounting, mmap page faults within ring bounds, and safe release after bus removal.
