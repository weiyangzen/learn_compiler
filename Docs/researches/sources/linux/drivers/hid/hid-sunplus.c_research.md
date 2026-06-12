# Research: sources/linux/drivers/hid/hid-sunplus.c

## Purpose

`hid-sunplus.c` supports a Sunplus wireless desktop device with a broken descriptor and nonstandard zoom usages. It repairs logical maximum bytes and maps vendor-like consumer usages to zoom keys.

## Important APIs/Data Structures

- `sp_report_fixup()` patches descriptor bytes near offsets 104-111 when it recognizes an invalid `0x0380` logical maximum pattern.
- `sp_input_mapping()` maps consumer usages `0x2003` and `0x2103` to `KEY_ZOOMIN` and `KEY_ZOOMOUT`.
- `sp_devices[]` binds to `USB_VENDOR_ID_SUNPLUS` and `USB_DEVICE_ID_SUNPLUS_WDESKTOP`.
- `sp_driver` registers report-fixup and input-mapping callbacks.

## Control Flow

During descriptor fixup, the driver checks that the descriptor is long enough and that offsets 104-106 match the known bad sequence. It logs the fix and changes both affected maximum values to `0x2103`. During input mapping, only Consumer Page usages are considered. The two special zoom usages are remapped and consumed; all other usages fall back to generic HID handling.

## Dependencies

The file depends on HID core, Linux input key constants, module infrastructure, and Sunplus IDs from `hid-ids.h`.

## Integration Points

This is a small HID quirk layer. It runs before generic parsing to make the descriptor acceptable and during HID input setup to produce standard evdev zoom keys.

## Risks

The descriptor patch is offset-specific and only checks a short byte pattern. New descriptor variants may not be fixed. The mapped usage IDs are outside common consumer-control zoom usage values, so they must remain tied to this exact device ID.

## Test/Build Signals

Build signals include successful registration of the `sunplus` HID driver. Runtime signals include the descriptor fixup log on the affected wireless desktop, successful HID parsing, and the device's zoom buttons producing `KEY_ZOOMIN` and `KEY_ZOOMOUT`.
