# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt2x00firmware.c

## Purpose
`rt2x00firmware.c` implements generic firmware request, validation dispatch, upload dispatch, firmware version reporting, and release for rt2x00 devices that advertise `REQUIRE_FIRMWARE`.

## Important APIs/Data Structures
The internal helper `rt2x00lib_request_firmware()` obtains the firmware filename from the driver callback, requests the firmware from the kernel firmware loader, validates non-empty contents, records the displayed firmware version, and calls the driver-specific `check_firmware()` callback. Public functions are `rt2x00lib_load_firmware()` and `rt2x00lib_free_firmware()`.

## Control Flow
Firmware load exits immediately when `REQUIRE_FIRMWARE` is not set. If no firmware is cached, it requests and validates one. Then it calls the driver `load_firmware()` callback with the firmware bytes. After upload it clears the association LED because firmware upload can disturb LED state. Free releases any cached firmware and clears the pointer.

## Dependencies
The file depends on the kernel firmware loader, `wiphy_dev()` for the request device, rt2x00 logging, firmware capability flags, driver callbacks in `rt2x00lib_ops`, and LED helpers.

## Integration Points
`rt2x00lib_start()` calls `rt2x00lib_load_firmware()` before device initialization. Bus/chip drivers provide firmware name, check, and load callbacks; RT2800 PCI and USB use this path while SoC stubs should not be reached if firmware is not required.

## Risks
Firmware version is read from the last four and three bytes of the image, so malformed but non-empty images still need driver validation to catch layout errors. Callback return codes must match `FW_OK`, `FW_BAD_CRC`, `FW_BAD_LENGTH`, and `FW_BAD_VERSION`. Cached firmware persists until remove/free, so resume/start paths reuse prior data.

## Test/Build Signals
Build with `CONFIG_RT2X00_LIB_FIRMWARE`. Runtime signals include correct firmware filename logging, successful `request_firmware()`, driver validation, wiphy firmware version population, successful upload, sensible errors for missing/bad firmware, and release on device removal.
