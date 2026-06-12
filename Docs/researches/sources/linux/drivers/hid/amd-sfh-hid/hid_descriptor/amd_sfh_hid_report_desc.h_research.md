# Research: sources/linux/drivers/hid/amd-sfh-hid/hid_descriptor/amd_sfh_hid_report_desc.h

## Purpose
This header contains the static HID report descriptor byte arrays used to expose AMD SFH sensors to the HID core.

## Important APIs/Data Structures
- `accel3_report_descriptor` describes a 3D accelerometer with feature and input fields.
- `gyro3_report_descriptor` describes a 3D gyroscope.
- `comp3_report_descriptor` describes a 3D magnetometer/compass.
- `als_report_descriptor` describes ambient light and color-related data.
- `hpd_report_descriptor` describes human presence detection.
- The arrays encode HID usage pages, report IDs, feature reports, input reports, logical/physical ranges, and units.

## Control Flow
There is no executable flow. Descriptor implementation files copy the selected static array into an allocated report descriptor buffer and report its size to the HID parser.

## Dependencies
These arrays must align exactly with packed report structs in `amd_sfh_hid_desc.h` and with the report-generation logic in both descriptor C files. They depend on HID sensor usage definitions remaining compatible with the encoded byte constants.

## Integration Points
`amd_sfh_hid_desc.c` and `sfh1_1/amd_sfh_desc.c` both reuse these arrays. `amd_sfh_hid.c` passes copied descriptors to `hid_parse_report()` during virtual HID device creation.

## Risks
Because descriptors are raw bytes, mistakes are hard to review and can fail only at HID parse time or through wrong userspace behavior. A report ID or field-size mismatch with the generated report structs can corrupt interpretation of sensor data.

## Test/Build Signals
Compile coverage is weak because byte arrays always compile. Stronger signals are HID descriptor parse success, hid-recorder/hid-tools inspection, and userspace seeing the expected accelerometer, gyro, magnetometer, ALS, and HPD capabilities.
