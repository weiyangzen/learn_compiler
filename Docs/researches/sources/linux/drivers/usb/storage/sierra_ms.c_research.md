# Research: sources/linux/drivers/usb/storage/sierra_ms.c

## Purpose
`sierra_ms.c` implements Sierra Wireless TRU-Install mode-switch logic for devices that initially expose a USB mass-storage installer. It can force modem mode, force mass-storage mode, or apply normal logic based on whether the device reports a full Linux software package.

## Important APIs/Data Structures
- Module parameter `swi_tru_install` selects `TRU_NORMAL`, `TRU_FORCE_MS`, or `TRU_FORCE_MODEM`.
- `struct swoc_info` is the packed vendor response containing revision, Linux SKU, and Linux version fields.
- `containsFullLinuxPackage()` classifies SKU ranges that should remain in mass-storage mode.
- `sierra_set_ms_mode()` sends a vendor control request to switch SWoC mode.
- `sierra_get_swoc_info()` reads SWoC information through a vendor control request and fixes endian fields.
- `truinst_show()` exposes SWoC information through a read-only sysfs device attribute.
- `sierra_ms_init()` is the init entry point used by the usb-storage unusual-device framework.

## Control Flow
- `sierra_ms_init()` obtains the USB device from `us->pusb_dev` and branches on `swi_tru_install`.
- In force-modem mode, it sends the vendor mode-switch request and returns `-EIO` so the mass-storage binding stops after the device changes mode.
- In force-mass-storage mode, it skips SWoC checks and creates the `truinst` sysfs attribute.
- In normal mode, it allocates `swoc_info`, retries the SWoC info request up to three times with delays, logs the parsed fields, and switches to modem mode if the reported SKU does not contain a full Linux package.
- When remaining in mass-storage mode, it creates the `truinst` sysfs attribute for later inspection.

## Dependencies
- Uses USB vendor control messages through `usb_control_msg()`.
- Uses usb-storage `struct us_data` only for device/interface access and debug logging.
- Uses SCSI/usb-storage headers for integration but does not implement a transport.
- Uses sysfs `DEVICE_ATTR_RO` to expose TRU-Install information.

## Integration Points
- Intended as an unusual-device initialization helper for Sierra devices.
- Runs before normal mass-storage operation and can deliberately abort binding to trigger modem re-enumeration.
- The sysfs file is attached to the USB interface device while mass-storage mode remains active.

## Risks
- SKU range checks encode policy in numeric ranges; new Sierra package IDs may be misclassified.
- Returning `-EIO` after mode switch is expected behavior but can be confused with a failure.
- The sysfs attribute is created in init, but removal behavior is not visible in this file.
- Control-message retries are limited, so slow devices may fail normal detection.

## Test/Build Signals
- Build signals include the `sierra_ms_init()` definition matching its included declaration and successful sysfs attribute creation code.
- Runtime debug output reports force mode, normal SWoC logic, query failures, parsed SKU/version, and switch attempts.
- Tests should cover all three module parameter modes, SWoC query retry/failure, SKU classification boundaries, sysfs `truinst` output, and modem re-enumeration after forced or policy-driven switching.
