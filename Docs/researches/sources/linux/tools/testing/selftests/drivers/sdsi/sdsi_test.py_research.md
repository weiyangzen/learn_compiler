# Research: sources/linux/tools/testing/selftests/drivers/sdsi/sdsi_test.py

## Purpose
Pytest suite for the Intel SDSi auxiliary-device sysfs ABI, mailbox write constraints, hot-unbind behavior, and optional leak checking.

## Important APIs/Data Structures
`glob('/sys/bus/auxiliary/devices/intel_vsec.sdsi.*')`, sysfs files `guid`, `provision_akc`, `provision_cap`, `state_certificate`, `registers`, `driver/unbind`, `lsmod`, `modprobe`, errno assertions, and `/sys/kernel/debug/kmemleak`.

## Control Flow
At import time it discovers SDSi sockets. Tests verify the module is listed, per-socket sysfs files exist, permissions/ownership/sizes match expectations, writes to provision files reject seeks, `registers` supports offset reads, 1017-byte AKC writes return `EOVERFLOW`, open provision fds return `ENODEV` after PCI unbind, and kmemleak is empty after unbind and module removal when enabled.

## Dependencies
Requires pytest, Intel SDSi/VSEC hardware or emulation, root access to sysfs writes and module operations, and optional kmemleak debugfs.

## Integration Points
Driven by `sdsi.sh`; maps directly to the `intel_sdsi` driver's auxiliary device and sysfs contract.

## Risks
Class parametrization over zero sockets silently yields no per-socket tests. Tests unbind devices and remove modules, which can disturb the host. Size and GUID assumptions are hardware/driver-version sensitive.

## Test/Build Signals
Pytest pass/fail/skip output is the primary signal; wrapper translates that into kselftest status.
