# Research: sources/linux/include/linux/mtd/blktrans.h

## Purpose
`mtd/blktrans.h` declares the MTD block translation layer that exposes raw MTD devices through block-device style operations.

## Important APIs/Data Structures
It defines `struct mtd_blktrans_dev` with MTD pointer, block device/disk state, geometry, open count, kref, mutex, and private data; `struct mtd_blktrans_ops` with name, major, part bits, block size, device size policy, and callbacks for read/write/discard/flush/open/release/getgeo/add/remove/background control. APIs register/deregister translation drivers, add/delete translated devices, cease background work, and provide `module_mtd_blktrans()`.

## Control Flow
A translation driver registers ops, creates an `mtd_blktrans_dev` for each supported MTD, handles block I/O by translating sectors to MTD reads/writes/erases, and unregisters devices/drivers on removal. Reference and mutex fields protect device lifetime and opens.

## Dependencies
It depends on mutexes, krefs, sysfs, block geometry declarations, MTD core types, file/inode types, and module driver macros.

## Integration Points
Used by MTD block translation drivers such as mtdblock/FTL-style layers that present flash as block devices.

## Risks
Raw flash erase/write semantics do not match ordinary block devices; missing discard/flush/background handling can corrupt data or stall removal. Lifetime must coordinate open block devices with disappearing MTD devices.

## Test/Build Signals
Build signals include MTD block translation driver compilation. Runtime signals include block device creation/removal, reads/writes, discard/flush behavior, geometry reporting, and module unload with open devices.
