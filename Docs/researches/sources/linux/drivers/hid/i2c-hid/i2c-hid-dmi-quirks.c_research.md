# Research: sources/linux/drivers/hid/i2c-hid/i2c-hid-dmi-quirks.c

## Purpose
This file provides DMI-scoped overrides for HID-over-I2C devices whose firmware descriptors or platform-specific behavior are wrong. It mainly supplies a synthetic SIPODEV/SP1064 HID descriptor and report descriptor for specific low-cost laptops, plus a system-specific ELAN touchscreen inversion quirk.

## Important APIs/Data Structures
- `struct i2c_hid_desc_override` groups an I2C HID descriptor override, HID report descriptor bytes and size, and the expected I2C device name.
- `sipodev_desc` contains the replacement HID-over-I2C descriptor and HID report descriptor for `SYNA3602:00`.
- `i2c_hid_dmi_desc_override_table` maps DMI vendor/product matches to `sipodev_desc`.
- `i2c_hid_dmi_quirk_table` maps DMI matches to a `hid_device_id` carrying HID quirk bits.
- Exported helpers are `i2c_hid_get_dmi_i2c_hid_desc_override()`, `i2c_hid_get_dmi_hid_report_desc_override()`, and `i2c_hid_get_dmi_quirks()`.

## Control Flow
The core driver calls the descriptor override helpers during descriptor fetch and report parsing. Each helper uses `dmi_first_match()` against the descriptor override table, then verifies the actual I2C device name before returning override data. The quirk helper matches the platform table first and then compares the HID vendor/product IDs before returning `driver_data` quirk bits.

## Dependencies
- Linux DMI and HID match structures.
- `i2c-hid.h` for `struct i2c_hid_desc` and helper prototypes.
- `../hid-ids.h` for vendor identifiers such as ELAN.
- Core I2C HID code consumes all exported helpers.

## Integration Points
- `i2c_hid_fetch_hid_descriptor()` can replace the hardware descriptor with the DMI override.
- `i2c_hid_parse()` can replace the report descriptor with DMI-provided bytes.
- `__i2c_hid_core_probe()` ORs DMI HID quirks into `hid->initial_quirks`.
- The DMI table tightly couples platform identity, I2C device name, and descriptor payload.

## Risks
- The synthetic report descriptor is large, opaque byte data; any size mismatch or malformed field directly affects HID parsing.
- DMI matches are exact and platform-specific, so nearby model variants may be missed or accidentally matched if firmware strings are reused.
- The descriptor override uses a union view of byte data as `struct i2c_hid_desc`; layout assumptions must remain compatible with the packed descriptor structure.
- Returning static descriptor memory means callers must distinguish override data from allocated buffers, as the core does with `use_override`.

## Test/Build Signals
- This file only builds when DMI support is enabled through the declarations in `i2c-hid.h`; otherwise inline stubs return no overrides.
- Runtime signals are core-driver debug messages saying descriptor/report descriptor overrides are in use.
- Validation comes from successful HID descriptor validation and `hid_parse_report()` on affected DMI systems.
