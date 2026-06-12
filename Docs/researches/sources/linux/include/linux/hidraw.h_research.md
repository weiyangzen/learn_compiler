# Research: sources/linux/include/linux/hidraw.h

## Purpose
This header defines in-kernel state and lifecycle hooks for the HIDRAW character-device interface, which exposes raw HID reports to userspace.

## Important APIs/Data Structures
`struct hidraw` tracks minor, existence/open counts, wait queue, HID device, device node, lock, and reader list. `struct hidraw_report` holds one buffered report. `struct hidraw_list` stores a ring buffer, async notification, owning hidraw device, list node, read mutex, and revoked state.

## Control Flow
HID core initializes hidraw support, connects eligible devices, queues raw report events into reader buffers, and disconnects/revokes readers during removal. Without `CONFIG_HIDRAW`, init/event operations are no-ops and connect fails.

## Dependencies
It includes `uapi/linux/hidraw.h` and uses wait queues, spinlocks, mutexes, fasync, and HID device types.

## Integration Points
It integrates generic HID report paths with the `/dev/hidraw*` ABI used by device-specific userspace tools.

## Risks
Ring buffer head/tail updates, revoked readers, and disconnect races are critical. Raw reports are protocol data, so length handling must match `HIDRAW_BUFFER_SIZE` and actual report sizes.

## Test/Build Signals
Build with and without `CONFIG_HIDRAW`. Runtime tests should read/write raw reports, poll/select, receive async notifications, and handle hot unplug cleanly.
