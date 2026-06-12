# Research: sources/linux/drivers/net/ethernet/sfc/falcon/mtd.c

## Purpose
This file adapts NIC-specific nonvolatile storage partitions to the Linux MTD subsystem. It registers, unregisters, renames, erases, syncs, reads, and writes EF4 MTD partitions through callbacks supplied by the NIC type.

## Important APIs/Data Structures
The key public functions are `ef4_mtd_add()`, `ef4_mtd_remove()`, and `ef4_mtd_rename()`. Private helpers are `ef4_mtd_erase()`, `ef4_mtd_sync()`, and `ef4_mtd_remove_partition()`. The main data structure is `struct ef4_mtd_partition`, embedded with `struct mtd_info`, a list node, partition names, and device/type labels.

## Control Flow
`ef4_mtd_add()` iterates over a caller-supplied array of partition records, initializes each `mtd_info`, delegates naming to `efx->type->mtd_rename()`, registers the device, and appends it to `efx->mtd_list`. If registration fails, it unregisters the partitions already added and returns `-ENOMEM`. Erase and sync operations are MTD callbacks that delegate to `efx->type` operations; sync logs failures with partition identity.

`ef4_mtd_remove()` refuses registered netdev state via `WARN_ON(ef4_dev_registered(efx))`, unregisters all partitions in list order, and frees the original allocation. `ef4_mtd_remove_partition()` retries unregister while MTD reports `-EBUSY`, sleeping one second between attempts. `ef4_mtd_rename()` requires RTNL and delegates name recomputation for every partition.

## Dependencies
This file depends on Linux MTD, module ownership, slab allocation, RTNL assertions, and driver definitions in `net_driver.h` and `efx.h`. It requires the NIC type to provide MTD callbacks under `CONFIG_SFC_FALCON_MTD`.

## Integration Points
The MTD layer calls `_erase`, `_read`, `_write`, and `_sync` through the registered `mtd_info`. NIC-type code supplies partition layout, low-level flash/EEPROM access, and naming. Netdev rename flows use `ef4_mtd_rename()` so exposed MTD names track the network device name. Device teardown calls `ef4_mtd_remove()`.

## Risks
`ef4_mtd_add()` assumes all partition records are in one allocation because `ef4_mtd_remove()` frees the first list entry as the base pointer. `sizeof_part` must match the concrete partition record stride. Unregister can wait indefinitely while partitions are busy. Failure mapping is coarse: register failure returns `-ENOMEM` regardless of the specific `mtd_device_register()` error. MTD operations trust the NIC-type callbacks for bounds, locking, and flash semantics.

## Test/Build Signals
Build signals depend on MTD configuration and availability of all `ef4_nic_type` MTD callbacks. Runtime signals include partition registration under MTD, correct partition names after netdev rename, successful read/write/erase/sync operations, clean teardown without busy-loop warnings, and no use-after-free after removal.
