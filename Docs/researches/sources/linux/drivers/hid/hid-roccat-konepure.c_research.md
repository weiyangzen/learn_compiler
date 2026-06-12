# Research: sources/linux/drivers/hid/hid-roccat-konepure.c

## Purpose
This driver supports ROCCAT KonePure and KonePure Optical mice. It uses the common2 ROCCAT helper layer to expose configuration reports and forwards button-report interrupts to the ROCCAT char-device interface.

## Important APIs/Data Structures
The file-local `struct konepure_mouse_report_button` describes report number 3 button reports. Generated binary attributes include `actual_profile`, `control`, `info`, `talk`, `macro`, `sensor`, `tcu`, `tcu_image`, `profile_settings`, and `profile_buttons`. Driver state uses `struct roccat_common2_device`.

## Control Flow
Probe parses and starts HID, then `konepure_init_specials()` only allocates state on the mouse-protocol interface. It initializes the common2 device lock and registers the `konepure` class with a char-device report size matching the button report struct. Raw events ignore non-mouse interfaces and non-report-3 data; matching reports are passed unchanged to `roccat_report_event()` when claimed.

## Dependencies
The file depends on HID, USB protocol checks, `hid-roccat-common.h` macro-generated sysfs callbacks, and `<linux/hid-roccat.h>`.

## Integration Points
This is a lean common2-based ROCCAT driver: sysfs report transfer is fully delegated to common helpers, while interrupt forwarding is pass-through. The driver matches KonePure and KonePure Optical IDs.

## Risks
Raw forwarding trusts the report layout and does not check `size` before using `data[0]`. It forwards raw button-report bytes without translation, so userspace ABI depends on firmware layout. Exact common2 sysfs sizes must match hardware reports.

## Test/Build Signals
Build confirms macro-generated attributes and driver registration. Runtime testing should read/write binary attributes and verify report-3 button events reach the ROCCAT char device.
