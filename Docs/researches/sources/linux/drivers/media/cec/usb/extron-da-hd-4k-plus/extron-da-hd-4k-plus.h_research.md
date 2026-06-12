# Research: sources/linux/drivers/media/cec/usb/extron-da-hd-4k-plus/extron-da-hd-4k-plus.h

## Purpose
This header defines the Extron DA HD 4K Plus driver’s device and per-port state shared between the main driver and splitter helper integration.

## Important APIs/Data Structures
`struct extron_port` embeds `struct cec_splitter_port` and stores the CEC adapter, V4L2 video device/control handler, EDID buffers, completions, RX message queue, TX completion state, physical address, signal/EDID flags, and video-device lock. `struct extron` embeds `struct cec_splitter` and stores serio access, port arrays, unit strings, V4L2 device, setup thread, delayed EDID work, EDID read state, command buffers, and global completions.

## Control Flow
The header has no executable flow. It defines fields consumed by connect/setup, serial interrupt parsing, EDID work, CEC callbacks, V4L2 ioctls, and disconnect cleanup in the main C file.

## Dependencies
It includes kernel kthread/serio/workqueue headers, CEC APIs, V4L2 control/device/event/ioctl headers, and the local `cec-splitter.h`.

## Integration Points
The main Extron C file includes this header and uses these structs as the central object model. The splitter helper uses the embedded splitter fields to maintain CEC policy state.

## Risks
The state layout spans multiple concurrency domains: serio command replies, workqueues, kthread setup, V4L2 file operations, and CEC adapter callbacks. Locking comments identify message and video-device protection but require disciplined use.

## Test/Build Signals
Compilation validates that all dependent media/CEC/V4L2 types are available. Runtime validation is through stable per-port registration, queue handling, EDID updates, and disconnect cleanup without use-after-free.
