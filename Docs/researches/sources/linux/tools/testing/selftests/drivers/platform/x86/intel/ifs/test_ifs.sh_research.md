# Research: sources/linux/tools/testing/selftests/drivers/platform/x86/intel/ifs/test_ifs.sh

## Purpose
Functional test for the Intel IFS driver sysfs ABI, scan image loading, CPU scan execution, and array BIST mode.

## Important APIs/Data Structures
`modprobe intel_ifs`, `/sys/devices/virtual/misc/intel_ifs_0` and `_1`, `current_batch`, `run_test`, `status`, `details`, `/sys/devices/system/cpu/*/online`, firmware files under `/lib/firmware/intel/ifs_0`, and kselftest exit codes.

## Control Flow
The script records CPU family/model/stepping, derives platform scan interval constraints, onlines CPUs, loads the IFS module if needed, validates sysfs entries, finds firmware images matching the CPU FMS, tests loading a valid image, corrupts and restores one image for negative testing, scans sibling CPUs for all available images, loops on one random CPU with platform-specific delay, and runs array BIST mode when its sysfs directory exists. Cleanup restores firmware, CPU online state, and module state.

## Dependencies
Requires root, supported Intel family/model, kernel `intel_ifs`, writable CPU hotplug sysfs, firmware image files, `shuf`, `dd`, and module management.

## Integration Points
Covers the platform/x86 IFS driver ABI and firmware interaction from the kselftest framework.

## Risks
It modifies firmware files in place, hotplugs CPUs, and unloads modules; cleanup failures can leave the environment altered. The negative image test writes random data into the firmware directory and assumes the original can be moved back.

## Test/Build Signals
Logs to `/tmp/ifs_logs.$$`, summarizes PASS/SKIP/FAIL markers, and exits with kselftest PASS/FAIL/XFAIL/SKIP numeric status.
