# Research: sources/linux/drivers/vfio/debugfs.c

## Purpose
This file creates VFIO debugfs entries for device internals, especially migration state and migration feature reporting.

## Important APIs and Data Structures
It maintains `vfio_debugfs_root` and provides `vfio_device_debugfs_init()`, `vfio_device_debugfs_exit()`, `vfio_debugfs_create_root()`, and `vfio_debugfs_remove_root()`. Seqfile readers report migration state and feature flags.

## Control Flow
Core initialization creates `/sys/kernel/debug/vfio`. Per-device init creates a directory named after the underlying device. If `vdev->mig_ops` exists, it creates a `migration` subdirectory with `state` and `features` seqfiles. Exit removes the per-device tree recursively.

## Dependencies
Dependencies include debugfs, seq_file, VFIO migration flags/ops, and `vfio.h` state layout.

## Integration Points
VFIO core calls these helpers when `CONFIG_VFIO_DEBUGFS` is enabled. Variant drivers such as the HiSilicon ACC VFIO PCI driver can look up the migration debugfs directory and add vendor-specific files below it.

## Risks
State reporting depends on `migration_get_state()` succeeding; failure returns `-EINVAL`. New migration states must update the switch and `BUILD_BUG_ON` guard. Debugfs is diagnostic only and should not be treated as ABI.

## Test and Build Signals
Signals include root creation/removal, per-device debug directories, correct state strings for all migration states, feature strings for stop-copy, P2P, pre-copy, and dirty tracking, and clean recursive removal.
