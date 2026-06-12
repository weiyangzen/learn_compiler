# Research: sources/linux/drivers/hid/amd-sfh-hid/amd_sfh_hid.h

## Purpose
This header declares the AMD SFH HID transport state shared between the client layer and the HID low-level driver.

## Important APIs/Data Structures
- `MAX_HID_DEVICES` limits tracked virtual HID devices to seven.
- `AMD_SFH_HID_VENDOR` and `AMD_SFH_HID_PRODUCT` define the virtual HID identity.
- `struct request_list` tracks queued HID report requests.
- `struct amd_input_data` stores per-device DMA sensor memory pointers and input report buffers.
- `struct amdtp_cl_data` owns virtual HID devices, descriptors, feature/input buffers, sensor status, DMA addresses, work items, and the request list.
- `struct amdtp_hid_data` links a HID instance back to client state and its wait queue.
- Declared functions include `amdtp_hid_probe()`, `amdtp_hid_remove()`, `amd_sfh_get_report()`, `amd_sfh_set_report()`, and `amdtp_hid_wakeup()`.

## Control Flow
There is no direct runtime flow in the header. The structures define how initialization, report request queuing, periodic input reporting, and HID wait completion coordinate across C files.

## Dependencies
The declarations assume HID core types, Linux lists, delayed work, and wait queues are visible through including source files. `amdtp_cl_data` is also coupled to descriptor sizing and MP2 sensor status conventions.

## Integration Points
`amd_sfh_client.c` fills most `amdtp_cl_data` fields, while `amd_sfh_hid.c` consumes descriptor arrays and stores virtual HID device pointers. `amd_sfh_common.h` embeds `struct amd_input_data` in `struct amd_mp2_dev`.

## Risks
Several arrays are indexed by discovered HID-device order and bounded only by `MAX_HID_DEVICES`; sensor discovery must not exceed that limit. The `request_list` name is used for both list head storage and allocated nodes, so callers must initialize it correctly.

## Test/Build Signals
Compile failures catch signature drift between client and HID files. Runtime validation comes from creating multiple sensors, issuing simultaneous HID report requests, and deinitializing without leaked or dangling HID device pointers.
