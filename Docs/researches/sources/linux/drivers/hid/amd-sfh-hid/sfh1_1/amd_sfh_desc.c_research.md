# Research: sources/linux/drivers/hid/amd-sfh-hid/sfh1_1/amd_sfh_desc.c

## Purpose
This file provides descriptor and report-generation callbacks for AMD SFH 1.1 devices, where sensor data is read from a firmware-provided virtual sensor memory region instead of the legacy DMA buffer model.

## Important APIs/Data Structures
- `get_report_desc()`, `get_desc_size()`, `get_feature_rep()`, and `get_input_rep()` mirror the legacy descriptor callbacks for SFH 1.1 sensor IDs.
- `amd_sfh_float_to_int()` converts firmware IEEE-like 32-bit float values to rounded integers.
- `amd_sfh1_1_set_desc_ops()` installs callbacks into `amd_mp2_ops`.
- It uses `sfh_accel_data`, `sfh_gyro_data`, `sfh_mag_data`, `sfh_als_data`, `sfh_base_info`, and `hpd_status`.

## Control Flow
Initialization installs these ops. Descriptor callbacks copy static HID descriptor arrays and report sizes. Input report generation computes per-sensor MMIO offsets from `vsbase`, copies sensor records with `memcpy_fromio()`, converts values, and fills packed HID input reports. HPD is read through C2P registers.

## Dependencies
The file depends on SFH 1.1 interface structures, shared AMD SFH report structs, HID sensor constants, and static descriptor arrays. It also relies on `mp2->vsbase` being mapped by SFH 1.1 initialization.

## Integration Points
`sfh1_1/amd_sfh_init.c` calls `amd_sfh1_1_set_desc_ops()` before HID client setup. The common AMD SFH client workqueue then calls these callbacks through `amd_mp2_ops`.

## Risks
Float conversion and unit scaling differ per sensor; incorrect divisors can produce wrong user-visible readings. The code assumes the virtual sensor memory layout matches `SENSOR_DATA_MEM_SIZE_DEFAULT` and `OFFSET_SENSOR_DATA_DEFAULT`.

## Test/Build Signals
Runtime signals include successful descriptor parsing on MP2 1.1 hardware, plausible converted sensor values, ALS optional color data gated by feature bits, and correct HPD presence reports.
