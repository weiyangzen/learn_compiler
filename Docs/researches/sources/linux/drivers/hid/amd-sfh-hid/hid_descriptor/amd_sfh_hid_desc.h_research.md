# Research: sources/linux/drivers/hid/amd-sfh-hid/hid_descriptor/amd_sfh_hid_desc.h

## Purpose
This header defines the packed HID feature and input report structures used by AMD SFH sensor descriptors and report generation.

## Important APIs/Data Structures
- `enum desc_type` selects descriptor size, input report size, or feature report size.
- `struct common_feature_property` contains report ID, connection type, reporting state, power state, sensor state, and report interval.
- `struct common_input_property` contains report ID, sensor state, and event type.
- Sensor-specific packed reports cover accelerometer, gyroscope, magnetometer, ALS/ACS, and HPD feature/input data.
- `__packed` is essential because these structures are copied directly into HID report buffers.

## Control Flow
There is no direct flow. Descriptor source files instantiate these structs, fill fields from defaults or firmware data, then copy them into report buffers.

## Dependencies
The structures depend on the static HID report descriptors having the same field order and size. The descriptor implementation depends on `enum desc_type` to query sizes through `amd_mp2_ops`.

## Integration Points
Both legacy descriptor code and SFH 1.1 descriptor code use this shared report layout. The client layer allocates buffers sized from these structs, and the HID core consumes the resulting reports.

## Risks
Any field order, width, or packing change must be mirrored in the HID report descriptor byte arrays. Typos in field names are harmless to ABI but make maintenance harder. ABI mismatch can cause HID parser or userspace sensor consumers to interpret values incorrectly.

## Test/Build Signals
Builds catch struct name drift. Runtime validation requires descriptor parsing plus feature/input reports whose lengths match `sizeof()` values returned by descriptor callbacks.
