# Research: sources/linux/drivers/gpu/drm/imagination/pvr_test.c

## Purpose
This file defines a small KUnit suite for PowerVR device ID string parsing.

## Important APIs/Data Structures
- `decode_gpuid_string()` test case exercises `pvr_gpu_id_from_string()`.
- Test macros build valid and invalid GPU ID cases.
- `pvr_tests_cases` and `pvr_tests_suite` register the KUnit suite named `pvr`.

## Control Flow
The test iterates over table-driven cases, calls `pvr_gpu_id_from_string()` with each string, verifies the returned error code, and compares parsed B/V/N/C fields for successful cases.

## Dependencies
- `pvr_device.h` for `struct pvr_gpu_id` and parser declaration.
- KUnit headers and visibility support.
- Linux errno, string, and type helpers.

## Integration Points
- Provides regression coverage for the device identification parser used during PowerVR device setup.
- KUnit discovery registers the suite when tests are enabled.

## Risks
- Coverage is limited to GPU ID parsing; it does not test stream, VM, or sync code in this work item.
- Parser behavior changes require updating expected cases and invalid-string assumptions.

## Test/Build Signals
- KUnit suite `pvr` runs `decode_gpuid_string`.
- Build fails if parser symbols or `struct pvr_gpu_id` fields drift.
