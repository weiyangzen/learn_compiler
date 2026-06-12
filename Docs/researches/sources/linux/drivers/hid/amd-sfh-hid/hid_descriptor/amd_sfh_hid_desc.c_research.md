# Research: sources/linux/drivers/hid/amd-sfh-hid/hid_descriptor/amd_sfh_hid_desc.c

## Purpose
This file provides report descriptor, feature report, input report, and descriptor-size callbacks for the legacy/v2 AMD SFH HID client.

## Important APIs/Data Structures
- `get_report_descriptor()` copies the static descriptor for a sensor ID.
- `get_descr_sz()` returns descriptor, input report, or feature report sizes.
- `get_feature_report()` fills packed sensor feature reports with default state, power, reporting, and sensitivity properties.
- `get_input_report()` converts firmware sensor memory/register data into HID input reports.
- `amd_sfh_set_desc_ops()` installs these callbacks into `struct amd_mp2_ops`.

## Control Flow
Client initialization calls `amd_sfh_set_desc_ops()`, then uses `get_desc_sz()` and `get_report_descriptor()` to allocate and parse each HID device. On HID report requests or periodic polling, `get_feature_report()` or `get_input_report()` writes payloads into client buffers and returns the byte count.

## Dependencies
This file depends on static report descriptor arrays from `amd_sfh_hid_report_desc.h`, packed report structs from `amd_sfh_hid_desc.h`, sensor IDs and MMIO helpers from `amd_sfh_pcie.h`, and input buffers from `amd_sfh_hid.h`.

## Integration Points
It is the descriptor/report backend for `amd_sfh_client.c`. The HID low-level driver parses the descriptors this file copies, and the client sends generated reports via `hid_input_report()`.

## Risks
The generated report byte sizes must match the static HID descriptors. ALS and HPD read from registers on some platforms while other sensors read DMA memory, so platform-status checks must remain correct. Unit conversions divide firmware values by `AMD_SFH_FW_MULTIPLIER`.

## Test/Build Signals
Runtime checks include successful descriptor parsing, nonzero feature/input report sizes for all discovered sensors, plausible accelerometer/gyro/magnetometer/ALS/HPD values, and no "Invalid report size" errors.
