# Research: sources/linux/drivers/hid/hid-vivaldi.c

## Purpose
Registers HID support for ChromeOS Vivaldi keyboards and wires generic Vivaldi feature-map helpers into HID parsing and sysfs exposure.

## Important APIs/Data Structures
- `vivaldi_probe()`: allocates `struct vivaldi_data`, stores it as HID driver data, parses the descriptor, and starts HID.
- `vivaldi_table[]`: matches any HID bus device in `HID_GROUP_VIVALDI`.
- `hid_vivaldi`: HID driver using `.feature_mapping = vivaldi_feature_mapping` and `.driver.dev_groups = vivaldi_attribute_groups`.

## Control Flow
Probe allocates zeroed Vivaldi data with device-managed memory, stores it on the HID device, parses HID reports, and starts hardware with default connections. During parsing, HID core calls the shared feature mapping helper, which fills function-row metadata. Device groups from the common helper expose that metadata in sysfs.

## Dependencies
- HID core, module infrastructure, and `linux/input/vivaldi-fmap.h`.
- Shared declarations from `hid-vivaldi-common.h`.
- Devices classified into `HID_GROUP_VIVALDI`.

## Integration Points
- Thin concrete driver around `hid-vivaldi-common.c`.
- The allocated `struct vivaldi_data` satisfies the common helper's expectation that driver data begins with that structure.
- User space observes the function-row physical map through the common sysfs group.

## Risks
- No custom remove path exists; this relies on devm allocation and HID core cleanup.
- Any future extension of driver data must preserve `struct vivaldi_data` at the beginning.
- Matching by HID group is broad and depends on upstream device classification being correct.

## Test/Build Signals
- Build validates common helper symbols and Vivaldi data type availability.
- Runtime validation is successful HID start and correct `function_row_physmap` sysfs output on Vivaldi keyboards.
