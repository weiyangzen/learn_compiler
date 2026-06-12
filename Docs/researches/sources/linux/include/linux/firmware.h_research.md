# Research: sources/linux/include/linux/firmware.h

## Purpose
This header defines the kernel firmware loading and firmware-upload client interface.

## Important APIs/Data Structures
`struct firmware` stores firmware size, data pointer, page backing, and private metadata. Upload support includes `enum fw_upload_err`, `struct fw_upload`, and `struct fw_upload_ops` with prepare, write, poll, cancel, and cleanup callbacks. Loading APIs include `request_firmware`, `request_firmware_nowait`, `request_firmware_direct`, `request_firmware_into_buf`, `request_partial_firmware_into_buf`, `request_firmware_platform`, `release_firmware`, and cache helpers.

## Control Flow
Drivers request firmware by name and device, receive a `struct firmware`, consume its bytes, and call `release_firmware()`. Async callers provide a callback. Upload clients register ops, accept chunks, poll transfer status, and unregister when the device is removed.

## Dependencies
It includes kernel types, compiler annotations, cleanup helpers, and GFP allocation flags.

## Integration Points
Driver probe/init paths, userspace firmware fallback, platform firmware blobs, suspend/resume firmware caching, and device firmware upload sysfs support integrate through this header.

## Risks
Firmware lifetime is explicit; consumers must not retain data after release. Async callbacks must handle device teardown races. Upload callbacks must validate sizes and state transitions.

## Test/Build Signals
Build signals include drivers using firmware loading and firmware upload. Runtime signals include successful load/fallback/direct-load paths, missing firmware errors, suspend cache behavior, and firmware upload sysfs tests.
