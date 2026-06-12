# Research: sources/linux/drivers/platform/x86/intel/ifs/sysfs.c

## Purpose
This file defines the IFS sysfs ABI for viewing results, loading firmware batches, and running tests on selected CPUs.

## Important APIs/Data Structures
Static semaphore `ifs_sem` serializes firmware loading and test execution. Device attributes are `details`, `status`, `run_test`, `current_batch`, and `image_version`. `plat_ifs_attrs` applies to SAF/SBAF devices, while `plat_ifs_array_attrs` omits firmware-related attributes for Array BIST.

## Control Flow
Reads format the last scan details, simple status string, current batch, or loaded image version. Writing `run_test` parses a CPU number, takes `ifs_sem`, calls `do_core_test()`, and returns either the byte count or an error. Writing `current_batch` parses a batch byte, stores it, serializes with `ifs_sem`, and calls `ifs_load_firmware()`.

## Dependencies
The file depends on sysfs helpers, CPU ID limits, semaphores, and the `ifs.h` interfaces implemented by `load.c` and `runtest.c`.

## Integration Points
The attribute arrays are consumed by `core.c` when registering misc devices. Userspace controls IFS exclusively through these sysfs files under each `intel_ifs_<n>` misc device.

## Risks
The semaphore prevents concurrent tests and reloads; bypassing it would corrupt shared state. `status_show()` indexes `status_msg` directly, so `ifsd->status` must stay within defined values. Current-batch writes update `cur_batch` before load succeeds, while `current_batch_show()` reports `none` unless `loaded` is true.

## Test/Build Signals
Runtime signals include expected sysfs files per test type, serialized behavior under concurrent writes, valid firmware load via `current_batch`, and successful CPU tests via `run_test`. Build signals include exported attribute arrays matching declarations in `ifs.h`.
