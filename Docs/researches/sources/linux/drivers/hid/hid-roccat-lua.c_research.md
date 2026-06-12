# Research: sources/linux/drivers/hid/hid-roccat-lua.c

## Purpose
This driver supports ROCCAT Lua mouse configuration through a single binary `control` sysfs file backed by common2 USB feature-report transfers.

## Important APIs/Data Structures
`struct lua_device` stores the per-device mutex. `LUA_BIN_ATTRIBUTE_RW(control, CONTROL)` generates the binary control file, using `LUA_SIZE_CONTROL` and `LUA_COMMAND_CONTROL`. `lua_create_sysfs_attributes()` and `lua_remove_sysfs_attributes()` attach the file directly to the USB interface kobject.

## Control Flow
Probe requires USB, parses and starts HID, then allocates and initializes `struct lua_device` and creates the `control` binary sysfs file. Reads and writes require exact full-size access at offset zero, serialize through `lua_lock`, and call `roccat_common2_receive()` or `roccat_common2_send()`. Remove deletes the sysfs file, frees state, and stops HID hardware.

## Dependencies
The file depends on HID, USB, sysfs bin-file APIs, ROCCAT common2 helpers, and `hid-roccat-lua.h`.

## Integration Points
Unlike several ROCCAT drivers, Lua does not register a ROCCAT char device or raw-event hook. It exposes configuration directly under the USB interface's sysfs node while generic HID handles input.

## Risks
The sysfs parent lookup differs from class-backed ROCCAT drivers, so callback assumptions are Lua-specific. Writes use `roccat_common2_send()` without status polling. The unused `usb_dev` parameter in initialization suggests the state init is currently minimal.

## Test/Build Signals
Build validates the generated binary attribute and sysfs APIs. Runtime testing should read/write the eight-byte control report and confirm normal mouse input remains unaffected.
