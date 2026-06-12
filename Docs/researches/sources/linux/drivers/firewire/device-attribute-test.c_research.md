# Research: sources/linux/drivers/firewire/device-attribute-test.c

## Purpose
This file provides KUnit coverage for FireWire device and unit sysfs attribute extraction from configuration ROM layouts. It is intentionally included by `core-device.c` and is not a standalone compilation unit.

## Important APIs/Data Structures
The file defines two static ROM fixtures, `simple_avc_config_rom[]` and `legacy_avc_config_rom[]`, plus test cases `device_attr_simple_avc()` and `device_attr_legacy_avc()`. It uses internal `fw_device_type`, `fw_unit_type`, `config_rom_attributes`, `show_immediate()`, `show_text_leaf()`, and `get_modalias_ids()` from `core-device.c`. The suite is named `firewire-device-attribute`.

## Control Flow
Each test constructs static fake `fw_device` and `fw_unit` objects pointing at a ROM fixture, verifies type conversion helpers, allocates a KUnit buffer, calls show helpers for root and unit attributes, checks expected strings or failure codes, then verifies modalias ID extraction. The simple AV/C case validates direct root/unit directory behavior; the legacy case validates vendor-directory fallback/override behavior.

## Dependencies
It depends on KUnit and on private symbols in `core-device.c`, which is why it is included from that file under `CONFIG_FIREWIRE_KUNIT_DEVICE_ATTRIBUTE_TEST`. It also depends on the config ROM parser helpers and sysfs show functions being visible in the include context.

## Integration Points
`Kconfig` exposes `FIREWIRE_KUNIT_DEVICE_ATTRIBUTE_TEST`, and `core-device.c` includes this file when enabled. The tests protect sysfs/user-visible attributes such as vendor, model, vendor/model names, specifier/version, and unit modalias identity.

## Risks
Because this file includes internal implementation state directly, renaming static helpers or changing `fw_device_type`/`fw_unit_type` visibility can break tests. Static fixture lengths use `sizeof(array)` assigned to `config_rom_length`, while production code stores quadlet count; the tested helpers do not rely on this field for the exercised paths. The source is not standalone and would fail if added directly to the Makefile.

## Test/Build Signals
The expected signal is KUnit TAP output for suite `firewire-device-attribute` with both cases passing when `CONFIG_FIREWIRE_KUNIT_DEVICE_ATTRIBUTE_TEST=y/m` and `CONFIG_KUNIT` are enabled. Build signal is successful `core-device.c` compilation with the include active.
