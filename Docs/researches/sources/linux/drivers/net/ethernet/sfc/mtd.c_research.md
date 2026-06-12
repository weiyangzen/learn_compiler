# Research: sources/linux/drivers/net/ethernet/sfc/mtd.c

## Purpose
This file adapts SFC NIC flash/NVRAM partitions to the Linux MTD subsystem. It registers firmware-provided partition descriptors as MTD devices and forwards erase/read/write/sync operations to NIC-type callbacks.

## Important APIs/Data Structures
- `to_efx_mtd_partition()` maps `struct mtd_info` back to `struct efx_mtd_partition`.
- `efx_mtd_add()` initializes and registers an array of partitions.
- `efx_mtd_remove()` unregisters all partitions and frees the owning allocation.
- `efx_mtd_rename()` asks the NIC type to update partition names after netdev rename.
- `struct efx_mtd_partition` is defined in `net_driver.h` and contains list linkage, `struct mtd_info`, name fields, and type labels.

## Control Flow
Adding partitions iterates a caller-provided array using `sizeof_part`, fills common MTD fields, installs callbacks from `efx->type`, asks the NIC type to name the partition, registers it, and adds it to `efx->mtd_list`. On registration failure, already-registered partitions are removed in reverse. Removal requires the netdev not to be registered, unregisters each MTD device, waits if a partition is busy, removes list nodes, and frees the first partition allocation.

## Dependencies
The file depends on Linux MTD APIs, `rtnetlink` assertion for rename, sleep/retry behavior through `ssleep()`, and NIC-type callbacks `mtd_read`, `mtd_write`, `mtd_erase`, `mtd_sync`, and `mtd_rename`.

## Integration Points
NIC-family flash probing code allocates partition objects and calls `efx_mtd_add()`. The MTD subsystem calls back into this file, which dispatches to firmware or device-specific NVRAM handlers. Netdev rename paths call `efx_mtd_rename()` under RTNL.

## Risks
`efx_mtd_remove()` frees the first list entry as the base allocation, so callers must allocate partitions as one array and keep list order consistent. `efx_mtd_remove_partition()` loops indefinitely while unregister returns `-EBUSY`, which avoids unsafe removal but can hang teardown if users never release the device. Callback availability is assumed once partitions are registered.

## Test/Build Signals
Build requires MTD support and SFC NIC-type MTD callbacks. Runtime signals include partition registration under `/proc/mtd` or sysfs, successful read/write/erase/sync dispatch, rename under RTNL, clean unregister after users close MTD devices, and failure-path cleanup when one partition fails to register.
