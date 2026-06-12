# Research: sources/linux/sound/hda/codecs/side-codecs/cs35l41_hda_property.h

## Purpose

`cs35l41_hda_property.h` exposes the CS35L41 HDA platform-property fixup entry point to the shared CS35L41 HDA driver. It keeps the large subsystem-ID policy table private to the `.c` file while allowing common probe logic to request ACPI/DSD property augmentation.

## Important APIs and Data Structures

- The include guard is `CS35L41_HDA_PROP_H`.
- It includes `<linux/device.h>` and `cs35l41_hda.h`.
- `cs35l41_add_dsd_properties(struct cs35l41_hda *cs35l41, struct device *physdev, int id, const char *hid)` is the single exported declaration.

## Control Flow

The header does not implement control flow. Callers pass the CS35L41 instance, physical ACPI/device node, bus-specific ID or address, and HID to `cs35l41_add_dsd_properties()`. The implementation then decides whether a table-driven or special-case property fixup applies.

## Dependencies

The declaration depends on `struct device` and `struct cs35l41_hda`. Because it includes `cs35l41_hda.h`, consumers also inherit the common CS35L41 HDA definitions needed by the implementation.

## Integration Points

This header is the compile-time boundary between common CS35L41 HDA probe code and the board-property policy module. It allows the common driver to remain focused on device initialization while delegating firmware-data repair to `cs35l41_hda_property.c`.

## Risks

The function signature encodes both the physical device and logical HID/ID inputs. Passing the wrong physical device, ACPI companion, bus address, or chip-select ID can cause property lookup to fail or produce the wrong amp index and GPIO mapping. The header has no inline fallback, so builds must include the implementation when the common code references it.

## Test and Build Signals

Build signals include successful inclusion from CS35L41 HDA code and a matching definition linked from `cs35l41_hda_property.c`. Runtime signals are observable through the implementation: correct fixup selection, valid hardware configuration, and normal common-probe continuation after the call.
