# Research: sources/linux/drivers/usb/misc/isight_firmware.c

## Purpose
This file implements a firmware loader for Apple USB iSight cameras that enumerate as firmwareless devices before becoming UVC-compatible cameras. It uploads `isight.fw` and then lets the device detach and reattach for the normal video driver.

## Important APIs/data structures
The main entry point is `isight_firmware_load()`, used as the USB probe callback. It requests one firmware blob, parses a compact record format of two-byte length and two-byte request/address fields, and sends chunks through vendor request `0xa0`.

## Control flow
Probe allocates a 50-byte transfer buffer, requests `isight.fw`, writes `1` to address `0xe600` to initialize or hold the firmware loader, then walks the firmware blob. Each record with length zero is skipped, length `0x8001` terminates successfully, and other records are sent in chunks of up to 50 bytes while incrementing the target request/address. Finally it writes `0` to `0xe600` to complete loading.

Disconnect is empty because the loader has no persistent state after probe.

## Dependencies
The file depends on USB core, firmware loading, slab allocation, and synchronous vendor control transfers. It binds to Apple vendor/product `0x05ac:0x8300`.

## Integration points
The module declares `MODULE_FIRMWARE("isight.fw")` so userspace firmware loading can provide the non-free extracted firmware. The expected follow-on integration is with `uvcvideo` after the camera re-enumerates with a usable device ID.

## Risks
The local firmware pointer is released at `out` even when `request_firmware()` failed before assignment, so this code relies on the local variable state being safe; this is a maintenance-sensitive pattern. Malformed records are detected only when chunk payloads exceed firmware size. Control writes require exact byte counts. The firmware format is private to this loader.

## Test/build signals
Build signals include `MODULE_FIRMWARE`, `MODULE_DEVICE_TABLE`, and `module_usb_driver()`. Runtime signals include successful request of `isight.fw`, exact control-transfer byte counts, device detach/reattach after completion, and subsequent camera binding by the UVC driver.
