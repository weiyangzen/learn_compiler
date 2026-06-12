# Research: sources/linux/drivers/hid/amd-sfh-hid/amd_sfh_client.c

## Purpose
This file implements the AMD SFH client layer that discovers MP2 sensors, allocates report buffers, starts/stops sensors, creates virtual HID devices, and services HID get-report requests.

## Important APIs/Data Structures
- `amd_sfh_hid_client_init()` and `amd_sfh_hid_client_deinit()` manage the non-SFH-1.1 HID client lifecycle.
- `amd_sfh_get_report()` queues `request_list` work for feature/input reports.
- `amd_sfh_work()` completes queued HID report requests with descriptor ops.
- `amd_sfh_work_buffer()` periodically pushes input reports for enabled sensors.
- `amd_sfh_resume()` and `amd_sfh_suspend()` are installed into `amd_mp2_ops`.
- `amdtp_cl_data`, `amd_input_data`, and `amd_mp2_sensor_info` are the central state carriers.

## Control Flow
Initialization installs descriptor ops, discovers sensor IDs with `amd_mp2_get_sensor_num()`, allocates DMA and HID report buffers, starts supported sensors, checks discovery status, and calls `amdtp_hid_probe()` for enabled non-operating-mode sensors. HID get-report requests enqueue nodes and schedule delayed work; periodic buffer work polls all enabled sensors and calls `hid_input_report()`.

## Dependencies
This file depends on PCI/DMA allocation, workqueues, HID report delivery, `amd_mp2_ops` callbacks from the PCI layer, and descriptor callbacks from `hid_descriptor/amd_sfh_hid_desc.c`.

## Integration Points
The PCI driver calls client init/deinit through `amd_sfh_pcie.c`. The HID low-level driver calls `amd_sfh_get_report()` and `amd_sfh_set_report()`. Descriptor code supplies sizes and report payload generation.

## Risks
The request queue assumes a non-empty list when `amd_sfh_work()` runs. Sensor state transitions depend on firmware responses and can leave virtual HID devices absent if discovery status is unexpected. Periodic polling holds the MP2 mutex while delivering reports, so callback latency matters.

## Test/Build Signals
Builds should cover `CONFIG_AMD_SFH_HID`. Runtime signals include sensor enable debug logs, HID device creation, successful feature/input report requests, suspend/resume cycling, and graceful cleanup on probe failure.
