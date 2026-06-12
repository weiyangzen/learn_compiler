# Research: sources/linux/drivers/hid/hid-roccat-savu.c

## Purpose
This driver supports the ROCCAT Savu mouse. It exposes common2 configuration reports and forwards special report-number-3 button/profile/CPI/sensitivity/multimedia events as compact ROCCAT userspace reports.

## Important APIs/Data Structures
Generated binary attributes cover `control`, `profile`, `general`, `buttons`, `macro`, `info`, and `sensor`. `struct roccat_common2_device` stores lock and char-device state. `savu_report_to_chrdev()` converts `struct savu_mouse_report_special` into `struct savu_roccat_report`.

## Control Flow
Probe requires USB, parses and starts HID, then initializes special state only on the mouse-protocol interface. It registers the `savu` class with char-device report size `sizeof(struct savu_roccat_report)`. Raw events ignore non-mouse interfaces and null state, then forward only report number 3 through the translated report structure.

## Dependencies
The file depends on HID, USB interface protocol checks, common2 sysfs macros, ROCCAT char-device APIs, and `hid-roccat-savu.h`.

## Integration Points
The driver delegates feature-report sysfs access to common2 and leaves standard HID mouse input to generic handling. Special events are exposed through the ROCCAT char device for userspace tools.

## Risks
Raw-event parsing does not verify `size` before checking the first byte and casting the data. The translation preserves only type plus two data bytes, so any future firmware extension would be dropped unless the report format changes.

## Test/Build Signals
Build validates macros and type use. Runtime testing should cover binary sysfs files and special report forwarding for profile/CPI/button events.
