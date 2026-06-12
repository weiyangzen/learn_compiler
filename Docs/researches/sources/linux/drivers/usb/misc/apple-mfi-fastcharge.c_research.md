# Research: sources/linux/drivers/usb/misc/apple-mfi-fastcharge.c

## Purpose
Registers a USB device-level driver that exposes a power-supply interface for Apple MFi-compatible devices and lets userspace switch between trickle and fast charge modes using a vendor-specific USB control request.

## Important APIs/Data Structures
`struct mfi_device` stores the USB device, registered `power_supply`, power-supply descriptor copy, and current charge type. Power-supply callbacks are `apple_mfi_fc_get_property()`, `apple_mfi_fc_set_property()`, and `apple_mfi_fc_property_is_writeable()`. USB device-driver callbacks are `mfi_fc_match()`, `mfi_fc_probe()`, and `mfi_fc_disconnect()`.

## Control Flow
Module init registers a `usb_device_driver`. Matching first filters Apple vendor ID and then accepts product IDs in the `0x1200..0x12ff` range. Probe allocates per-device state, creates a unique power-supply name based on bus/device number, initializes charge type to trickle, registers the power supply, and stores driver data on the USB device. Setting `POWER_SUPPLY_PROP_CHARGE_TYPE` resumes the USB device, sends vendor request `0x40` with trickle or 2500 mA values in `wValue` and `wIndex`, updates cached charge type on success, and drops runtime PM.

## Dependencies
Depends on the USB core, USB device-driver registration, power-supply subsystem, runtime PM helpers on the USB device, and memory allocation helpers. Kconfig selects `POWER_SUPPLY`.

## Integration Points
Userspace integrates through the power-supply class property `charge_type` on `apple_mfi_fastcharge_<bus>-<dev>`. The USB core invokes the device-level driver independently of interface drivers by using `.generic_subclass = 1`.

## Risks
The match table initially matches all Apple devices by vendor and relies on `.match()` and probe to filter product IDs. The vendor request is device-specific and assumes MFi behavior for the product-ID range. Cached `charge_type` changes only after successful control transfer, but external device state changes are not queried back. Runtime PM failures abort property writes.

## Test/Build Signals
Build signals include power-supply API availability and USB device-driver registration. Runtime signals include creation/removal of the named power-supply device, successful writes of trickle/fast charge type, control-message return codes, and no binding for Apple products outside `0x12nn`.
