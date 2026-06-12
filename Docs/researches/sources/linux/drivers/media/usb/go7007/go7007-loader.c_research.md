# Research: sources/linux/drivers/media/usb/go7007/go7007-loader.c

## Purpose
`go7007-loader.c` is a small USB firmware loader for GO7007 USB devices that enumerate as Cypress FX2 boot devices. It loads one or two board-specific firmware images so the device can re-enumerate into the operational GO7007 USB driver.

## Important APIs/Data Structures
- `struct fw_config` maps USB vendor/product IDs to `fw_name1` and optional `fw_name2`.
- `fw_configs[]` covers Sensoray 2250, Plextor PX-M402U/PX-TV402U, Lifeview LR192, and WIS Star Trek loader IDs.
- `go7007_loader_probe()` performs firmware lookup and download.
- `go7007_loader_disconnect()` clears interface data and logs disconnect.
- `go7007_loader_ids[]` and `go7007_loader_driver` bind the module to boot-mode USB IDs.

## Control Flow
On probe, the loader rejects devices with more than one USB configuration, matches the current vendor/product against `fw_configs[]`, requests the first firmware file, and downloads it with `cypress_load_firmware(..., CYPRESS_FX2)`. If the board entry has a second firmware name, it requests and downloads that file too. Any lookup, request, or download failure logs an error and returns `-ENODEV`.

## Dependencies
- Kernel USB driver binding and descriptor APIs.
- Firmware loader APIs and the `MODULE_FIRMWARE()` declarations for all referenced images.
- `cypress_firmware.h` and `cypress_load_firmware()` for FX2 download semantics.

## Integration Points
This module runs before `go7007-usb.c` can bind to the fully initialized device. Its firmware names match GO7007 board support in the operational USB driver. For Sensoray 2250, the two-stage firmware sequence is especially important because both `s2250-1.fw` and `s2250-2.fw` are loaded.

## Risks
- The loader assumes a single USB configuration and fails otherwise.
- Firmware download success may cause re-enumeration, so a zero probe return does not mean the streaming driver is ready yet.
- A missing firmware file produces only runtime failure; build-time checks only ensure the names are declared.
- The empty `MODULE_AUTHOR("")` is harmless but not useful for traceability.

## Test/Build Signals
- Build requires Cypress firmware helper support and USB module infrastructure.
- Runtime validation is seeing "loading firmware ..." followed by re-enumeration to a GO7007 operational ID.
- Negative-path signals include "unable to load firmware", "loader download failed", or "firmware download failed".
