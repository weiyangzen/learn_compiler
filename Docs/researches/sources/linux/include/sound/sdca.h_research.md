# Research: sources/linux/include/sound/sdca.h

## Purpose
This header defines base MIPI SDCA discovery data for SoundWire devices, including function descriptors, per-device SDCA metadata, quirks, and ACPI/SoundWire lookup/register helpers.

## Important APIs/Data Structures
`SDCA_MAX_FUNCTION_COUNT` limits discovered functions to eight. `struct sdca_function_desc` stores firmware node, function device, human-readable name, topology type, and ACPI address. `struct sdca_device_data` stores interface revision, number of functions, function descriptors, and optional SWFT table pointer. `enum sdca_quirk` defines known quirk flags. APIs include `sdca_lookup_functions`, `sdca_lookup_swft`, `sdca_lookup_interface_revision`, `sdca_device_quirk_match`, `sdca_dev_register_functions`, and `sdca_dev_unregister_functions`.

## Control Flow
For ACPI-backed SDCA SoundWire devices, the driver looks up functions, SWFT data, and interface revision, checks quirks, registers per-function devices, and unregisters them at teardown. When ACPI or SDCA support is disabled, inline stubs no-op or return neutral values.

## Dependencies
The header includes Linux types and kconfig helpers. Real helpers require both `CONFIG_ACPI` and `CONFIG_SND_SOC_SDCA`.

## Integration Points
SoundWire SDCA codec drivers use this base discovery layer before ASoC component population and optional FDL processing.

## Risks
Firmware-discovered function counts must not exceed the fixed array. Quirk matching can change topology handling. Disabled stubs can hide missing SDCA support while allowing builds.

## Test/Build Signals
Build signals are ACPI/SDCA enabled and disabled configurations. Runtime signals include correct function discovery, SWFT parsing, interface revision reporting, quirk behavior, and clean function-device registration/unregistration.
