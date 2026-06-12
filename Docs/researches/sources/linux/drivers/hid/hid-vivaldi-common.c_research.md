# Research: sources/linux/drivers/hid/hid-vivaldi-common.c

## Purpose
Provides shared ChromeOS Vivaldi keyboard helpers for reading function-row physical key mapping from HID feature reports and exposing it through sysfs.

## Important APIs/Data Structures
- `vivaldi_feature_mapping()`: parses the Google vendor function-row physmap feature usage and fills `struct vivaldi_data`.
- `function_row_physmap_show()`: sysfs show method delegating to `vivaldi_function_row_physmap_show()`.
- `vivaldi_attribute_groups[]`: exported device attribute group containing `function_row_physmap`.
- `vivaldi_is_visible()`: hides the sysfs file when no function-row keys were discovered.

## Control Flow
During HID feature mapping, the helper filters for the function-row physmap logical usage and ordinal usages within range. It allocates a report buffer, fetches the feature report via `hid_hw_raw_request()`, handles the unnumbered-report off-by-one convention, replays the raw feature through `hid_report_raw_event()` to populate field values, and stores the physical mapping value for the ordinal key. The sysfs attribute later renders the stored map and is visible only if at least one key was discovered.

## Dependencies
- HID feature report APIs.
- `linux/input/vivaldi-fmap.h` for `struct vivaldi_data`, maximum key count, and formatting helper.
- Exported symbols for use by concrete Vivaldi HID drivers.

## Integration Points
- Used by `hid-vivaldi.c` as its `.feature_mapping` callback and device attribute group.
- The helper assumes the HID driver data begins with `struct vivaldi_data`, so embedding/placement is part of the ABI.
- Exposes ChromeOS function-row metadata to user space through sysfs.

## Risks
- The driver-data layout assumption is implicit and can break if a caller embeds `struct vivaldi_data` at a nonzero offset.
- Feature report fetching during mapping can fail; the helper logs warnings and leaves entries unset.
- Unnumbered report adjustment is subtle and must stay aligned with HID core raw request behavior.

## Test/Build Signals
- Build validates exported symbols and Vivaldi fmap APIs.
- Runtime validation is the presence and content of `function_row_physmap` on devices with the relevant feature report.
