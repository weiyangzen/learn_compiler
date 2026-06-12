# Research: sources/linux/drivers/media/usb/hdpvr/hdpvr-core.c

## Purpose
Implements the HD PVR USB driver core: module parameters, USB ID matching, device allocation, firmware authorization/init, endpoint discovery, buffer/I2C/video registration, disconnect cleanup, and module registration.

## Important APIs/Data Structures
- `hdpvr_table` lists supported Hauppauge vendor/product IDs.
- Module parameters include `video_nr`, `hdpvr_debug`, `default_video_input`, `default_audio_input`, and `boost_audio`.
- `hdpvr_default_options` seeds `struct hdpvr_options`.
- `device_authorization()` reads firmware/status data, computes the challenge response, and sets AC3 capability.
- `hdpvr_probe()` and `hdpvr_disconnect()` are USB driver callbacks.

## Control Flow
Probe allocates `struct hdpvr_device`, initializes lists/mutexes/waitqueues and a V4L2 device, allocates `usbc_buf`, applies module default options, gets the USB device, discovers the bulk-in endpoint, authorizes/initializes hardware, allocates transfer buffers, optionally registers I2C/IR, then registers the video node. Disconnect marks the device disconnected, wakes waiters, disconnects V4L2, flushes the worker, cancels queues, removes I2C, unregisters video, and decrements the device counter.

## Dependencies
Uses USB core, V4L2 device helpers, media logging, optional I2C, workqueues, atomic counters, and helper functions from `hdpvr-control.c`, `hdpvr-video.c`, and `hdpvr-i2c.c`.

## Integration Points
This file wires all HD PVR submodules together. It passes initialized `struct hdpvr_device` state to buffer management and video registration, and exports `hdpvr_delete()` for the video-device release path.

## Risks
The authorization handshake is device/firmware-specific and fragile. Error paths must balance V4L2 registration, USB references, buffers, and optional I2C. `dev_nr` is a simple monotonic atomic bounded by `HDPVR_MAX`; device-number reuse behavior depends on disconnect order.

## Test/Build Signals
Successful probe should log firmware version and video-node attachment. Build signals include no unresolved references among the four HD PVR objects. Runtime tests should cover connect/disconnect, unsupported firmware warnings, default input parameters, AC3-capable firmware, and failure paths before/after buffer allocation.
