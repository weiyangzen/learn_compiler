# Research: sources/linux/include/linux/dmi.h

## Purpose
This header declares kernel interfaces for Desktop Management Interface and SMBIOS discovery, matching, and data lookup.

## Important APIs/data structures
- `enum dmi_device_type` and `enum dmi_entry_type` enumerate DMI/SMBIOS device and table entry kinds.
- `struct dmi_header`, `struct dmi_device`, `struct dmi_a_info_entry`, `struct dmi_a_info`, and `struct dmi_dev_onboard` expose parsed DMI records.
- Query APIs include `dmi_check_system()`, `dmi_first_match()`, `dmi_get_system_info()`, `dmi_find_device()`, `dmi_get_date()`, `dmi_get_bios_year()`, vendor/serial substring helpers, `dmi_walk()`, `dmi_match()`, memory-device lookup helpers, and `dmi_string_nosave()`.

## Control flow
Platform setup calls `dmi_setup()` to populate DMI state. Driver and quirk code later matches tables with `dmi_check_system()` or `dmi_first_match()`, queries string fields, walks raw records, or locates memory-device metadata. When `CONFIG_DMI` is disabled, inline stubs return neutral values such as `0`, `NULL`, `false`, `~0ul`, or `0xffff`.

## Dependencies
The header depends on `linux/mod_devicetable.h` for `struct dmi_system_id`, `linux/kobject.h`, errno values, and `CONFIG_DMI`.

## Integration points
DMI data is used by platform quirks, firmware/BIOS checks, driver allow/deny lists, onboard device enumeration, and memory device labeling.

## Risks
DMI firmware data is often incomplete or vendor-specific. Stub behavior can hide DMI absence unless callers check `dmi_available` or handle sentinel values. Raw string pointers from `dmi_string_nosave()` have lifetime expectations tied to parsed DMI storage.

## Test/build signals
Build signals include successful compilation with both `CONFIG_DMI` and stubbed configurations. Runtime signals include expected quirk matches on known systems, valid BIOS date parsing, and sane memory-device data returned by handle/slot helpers.
