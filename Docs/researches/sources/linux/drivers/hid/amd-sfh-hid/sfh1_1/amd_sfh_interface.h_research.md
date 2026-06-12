# Research: sources/linux/drivers/hid/amd-sfh-hid/sfh1_1/amd_sfh_interface.h

## Purpose
This header defines the SFH 1.1 firmware memory layout, command/response bitfields, sensor indices, sensor data records, and interface helper declarations.

## Important APIs/Data Structures
- `SENSOR_DATA_MEM_SIZE_DEFAULT`, `TOTAL_STATIC_MEM_DEFAULT`, and `OFFSET_SENSOR_DATA_DEFAULT` describe shared-memory layout.
- `enum sensor_index` names SFH 1.1 accelerometer, gyro, magnetometer, SRA, ALS, HPD, and `MAX_IDX`.
- `struct sfh_cmd_base` and `struct sfh_cmd_response` define command/response register bitfields.
- `struct sfh_base_info` describes platform, firmware, sensor list, and sensor properties.
- `struct sfh_accel_data`, `sfh_gyro_data`, `sfh_mag_data`, and `sfh_als_data` model per-sensor records.
- `struct hpd_status` and `struct sfh_op_mode` decode HPD and operating-mode registers.

## Control Flow
There is no direct flow. Runtime files compute offsets into `vsbase`, copy these structures from MMIO, and decode bitfields to produce HID reports or exported SFH info.

## Dependencies
It includes the shared AMD SFH common header for device state and ops. It assumes firmware-provided memory uses the exact field layout represented by these structs.

## Integration Points
The SFH 1.1 descriptor, initialization, and interface C files all include this header. The data definitions connect firmware memory, HID report generation, HPD sysfs state, and AMD PMF info export.

## Risks
This is firmware ABI. Structure packing, field widths, offsets, or enum values must not drift from the firmware layout. The duplicate `hpd_status` concept differs from the legacy header layout and must be used in the right path.

## Test/Build Signals
Runtime signals include valid `sfh_base_info` firmware version and sensor list, correct MMIO offset reads for all sensors, successful HPD/SRA/ALS info queries, and plausible HID input values.
