# Research: sources/linux/include/linux/mtd/mtd.h

## Purpose
Defines the core MTD device object, public kernel wrappers, OOB/pairing metadata, erase requests, partition/master state, notifier registration, and device lookup/registration APIs.

## Important APIs/data structures
`struct mtd_info` is the central MTD instance with type, flags, size, erase/write/OOB geometry, ECC stats, OOB layout, pairing scheme, function-pointer backend operations, parent/partition metadata, device/kref fields, and nvmem handles. Supporting structures include `erase_info`, `mtd_erase_region_info`, `mtd_oob_ops`, `mtd_oob_region`, `mtd_ooblayout_ops`, `mtd_pairing_info`, `mtd_pairing_scheme`, `mtd_part`, `mtd_master`, and `mtd_notifier`. APIs wrap erase, point/unpoint, read/write, OOB, OTP, writev, lock/unlock, bad-block, suspend/resume, registration, lookup, notifiers, OOB layout helpers, pairing helpers, and mmap capability queries.

Local declaration scan: 3 macros, 58 struct declarations, 0 enum declarations. Notable declarations include structs `mtd_info`, `erase_info`, `mtd_erase_region_info`, `mtd_req_stats`, `mtd_oob_ops`, `mtd_req_stats`.

## Control flow
Low-level drivers fill `struct mtd_info` and its underscored backend hooks, then register the device. Consumers call `mtd_*()` wrappers, which validate bounds, translate partition offsets to master offsets, select OOB layouts, and invoke master operations. Partition helpers walk parent chains and suspend/resume acts on the master device.

## Dependencies
Includes kernel core types, `uio`, lists, notifier, device, Open Firmware, nvmem provider, `mtd/mtd-abi.h`, and `asm/div64.h`; it also depends on errno, kref, mutex, and device model types through these includes. Direct include scan: `<linux/types.h>`, `<linux/uio.h>`, `<linux/list.h>`, `<linux/notifier.h>`, `<linux/device.h>`, `<linux/of.h>`, `<linux/nvmem-provider.h>`, `<mtd/mtd-abi.h>`, plus 1 more.

## Integration points
All MTD chip drivers, partition parsers, filesystems, block translation layers, UBI, nvmem, and user-facing char/block paths integrate through this contract.

## Risks
Drivers must not call underscored hooks directly and must initialize geometry consistently. Partition offset translation is easy to get wrong. OOB operations vary by mode and page boundary behavior. ECC return codes `-EUCLEAN` and `-EBADMSG` have semantic meaning for upper layers.

## Test/build signals
Build signals are broad MTD subsystem compilation. Runtime signals include `mtd_device_parse_register()` success, correct `/proc/mtd` or sysfs exposure, read/write/erase/OOB tests, bad-block handling, suspend/resume, and nvmem/OTP registration where applicable.
