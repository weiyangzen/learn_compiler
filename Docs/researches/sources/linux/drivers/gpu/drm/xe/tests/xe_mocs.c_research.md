# Research: sources/linux/drivers/gpu/drm/xe/tests/xe_mocs.c

## Purpose
This live KUnit file validates MOCS and L3CC programming on live devices, including persistence across reset.

## Important APIs/Data Structures
It defines `struct live_mocs` to carry GT/table state and helpers `live_mocs_init()`, `read_l3cc_table()`, `read_mocs_table()`, `mocs_kernel_test_run_device()`, and `mocs_reset_test_run_device()`.

## Control Flow
The kernel test initializes expected MOCS data, reads hardware MOCS/L3CC tables, and compares entries. The reset test captures/programs state, triggers reset-related flow, rereads tables, and verifies expected values remain.

## Dependencies
It depends on live Xe devices, KUnit, MOCS register/table helpers, GT access, runtime PM, and PCI live-device generation.

## Integration Points
The file exports `xe_mocs_test_suite` for live test registration. It protects cache policy programming used by command submission and memory access behavior.

## Risks
Hardware table size, GT type, and reset behavior differ by platform. Readback mismatches may indicate either programming bugs or platform-specific table expectations not reflected in the test.

## Test/Build Signals
Suite name is `xe_mocs`. Passing signals are matching MOCS/L3CC table entries before and after reset.
