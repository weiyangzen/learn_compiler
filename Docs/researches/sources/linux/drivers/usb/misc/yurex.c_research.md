# Research: sources/linux/drivers/usb/misc/yurex.c

## Purpose
This file implements a USB character driver for the Meywa-Denki and KAYAC YUREX counter device. It exposes a `/dev/yurex*` node that reads the current BBU count and writes small command packets for counter, LED, animation, version, and read operations.

## Important APIs and Data Structures
`struct usb_yurex` owns the USB device/interface, interrupt-in URB and buffer, HID class control URB and buffer, kref, I/O mutex, async queue, wait queue, spinlock, disconnect flag, and signed 64-bit BBU value. The command protocol is built from single-byte `CMD_*` constants and fixed eight-byte reports.

## Control Flow
`yurex_probe()` allocates state, finds an interrupt-in endpoint, configures a HID `SET_REPORT` control URB, submits the interrupt URB, stores interface data, and registers a USB class minor. The interrupt callback parses count/read packets or ACK packets, updates `bbu`, wakes waiters, sends SIGIO, and resubmits the URB. Open finds the interface by minor and takes a kref. Read formats `bbu`. Write builds a command report, submits the control URB, waits for ACK or timeout, then kills the URB to make it idle.

## Dependencies
The driver depends on USB core, HID request constants, coherent USB buffers, URBs, wait queues, fasync, krefs, mutexes, and user-copy helpers.

## Integration Points
The USB class driver registers `yurex%d` nodes. Userspace interacts via read/write/fasync file operations. The interrupt URB is the device-to-host event channel; the control URB is the host-to-device command channel.

## Risks
Writes rely on ACK interrupts for success and treat timeouts as I/O errors. The control buffer is shared under `io_mutex`, but interrupt updates use only the spinlock around `bbu`. Disconnect must poison both URBs, wake waiters, and preserve kref lifetime for open files.

## Test and Build Signals
Build coverage requires USB and HID header support. Runtime signals include device binding to `0c45:1010`, `/dev/yurex*` creation, successful interrupt URB resubmission, read output formatted as a decimal count, command writes receiving ACKs, SIGIO delivery on count updates, and clean behavior after unplug.
