# Research: sources/linux/tools/testing/selftests/zram/zram01.sh

## Purpose
Runs zram filesystem-fill scenarios to validate compressed block devices under mounted filesystem workloads.

## Important APIs/Data Structures
Defines `zram_fill_fs()` and relies on library functions for loading zram, setting disk sizes, formatting, mounting, and cleanup.

## Control Flow
The scenario configures zram disks, creates filesystems, mounts them, writes data until the filesystem is exercised, then unmounts and removes the devices.

## Dependencies
Depends on `zram_lib.sh`, filesystem tools such as `mkfs`, mount/umount, sysfs zram controls, and sufficient privileges.

## Integration Points
Covers the filesystem use case for zram devices in the selftest suite.

## Risks
Host filesystem tool availability, compression ratios, memory pressure, and stale mounts can influence results.

## Test/Build Signals
Success means data can be written to the zram-backed filesystem and cleanup completes without errors.
