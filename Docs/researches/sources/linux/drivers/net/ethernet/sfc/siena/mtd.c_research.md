# Research: sources/linux/drivers/net/ethernet/sfc/siena/mtd.c

## Purpose
`mtd.c` adapts NIC-specific nonvolatile-memory partitions to the Linux MTD subsystem. It registers, removes, syncs, erases, and renames `struct mtd_info` objects backed by operations supplied through `struct efx_nic_type`.

## Important APIs/Data Structures
- `struct efx_mtd_partition` is embedded in each partition and contains the Linux `mtd_info`, driver naming fields, and list node.
- `efx_siena_mtd_add()` initializes and registers an array of partition objects.
- `efx_siena_mtd_remove()` unregisters all partitions attached to a NIC and frees the original partition allocation.
- `efx_siena_mtd_rename()` refreshes partition names, normally after the net device name changes.
- Static callbacks `efx_mtd_erase()` and `efx_mtd_sync()` forward to NIC-type MTD methods.

## Control Flow
Add iterates across caller-provided partition records using `sizeof_part`, fills common `mtd_info` fields, delegates naming to `efx->type->mtd_rename()`, registers each MTD, and appends it to `efx->mtd_list`. On registration failure it unregisters all partitions already added and returns `-ENOMEM`.

Remove asserts the netdev is not registered, finds the first partition allocation, unregisters every list entry with retry-on-`-EBUSY`, deletes list nodes, then frees the partition array. Rename requires RTNL and calls the type-specific rename callback for each partition.

## Dependencies
- Uses Linux `mtd_info`, `mtd_device_register()`, and `mtd_device_unregister()`.
- Uses `rtnetlink` assertion for rename serialization.
- Depends on NIC type hooks: `mtd_read`, `mtd_write`, `mtd_erase`, `mtd_sync`, and `mtd_rename`.
- Stores partitions in `efx->mtd_list` from `struct efx_nic`.

## Integration Points
- NIC-specific NVRAM code allocates partition arrays and calls `efx_siena_mtd_add()`.
- MTD user-space interfaces call back into these wrappers, which dispatch to hardware-specific operations.
- Netdev rename paths call `efx_siena_mtd_rename()` to keep MTD names aligned with device names.

## Risks
- `efx_siena_mtd_remove_partition()` loops while unregister returns `-EBUSY`, so removal can block indefinitely if a user keeps the MTD open.
- `efx_siena_mtd_remove()` frees the first list entry's containing allocation, assuming all partitions came from one contiguous allocation.
- Registration failure maps all errors to `-ENOMEM`, losing original `mtd_device_register()` cause.
- Partitions are marked writable unless `MTD_NO_ERASE` is set; incorrect partition flags could expose unintended writes.

## Test/Build Signals
- Build depends on `CONFIG_SFC_SIENA_MTD` call sites and Linux MTD headers.
- Runtime signals include MTD partition creation, read/write/erase dispatch through the NIC type, successful sync, rename under RTNL, and clean module removal after user handles close.
