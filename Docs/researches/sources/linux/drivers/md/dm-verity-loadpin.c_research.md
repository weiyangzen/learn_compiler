# Research: sources/linux/drivers/md/dm-verity-loadpin.c

## Purpose
`dm-verity-loadpin.c` bridges dm-verity with LoadPin trust decisions. It determines whether a block device is a single-target dm-verity mapping whose root digest is listed in LoadPin's trusted root digest list and whose verity failure mode is strong enough for trusted execution decisions.

## Important APIs/Data Structures
- `LIST_HEAD(dm_verity_loadpin_trusted_root_digests)` defines the global list of trusted digests shared with LoadPin code.
- `is_trusted_verity_target()` checks target type, verity mode, root digest, and digest-list membership.
- `dm_verity_loadpin_is_bdev_trusted()` is the exported trust query for a `struct block_device`.
- It uses `struct dm_verity_loadpin_trusted_root_digest` from `<linux/dm-verity-loadpin.h>` and dm-verity exported helpers `dm_is_verity_target()`, `dm_verity_get_mode()`, and `dm_verity_get_root_digest()`.

## Control Flow
The public function rejects null devices and empty trusted lists, resolves the mapped device with `dm_get_md()`, obtains the live table under SRCU, requires exactly one target, and delegates target validation. Target validation accepts only dm-verity targets in `EIO`, `RESTART`, or `PANIC` modes, copies the root digest, compares it against trusted entries, frees the copy, and returns the result. The live table and mapped device references are always released on exit.

## Dependencies
This file depends on Linux list/kernel APIs, `<linux/dm-verity-loadpin.h>`, internal device-mapper headers `dm.h` and `dm-core.h`, and `dm-verity.h` for target inspection helpers.

## Integration Points
Security LoadPin code can add trusted root digests to the exported list and call `dm_verity_loadpin_is_bdev_trusted()` for filesystem backing devices. The file builds separately as `dm-verity-loadpin.o` when `CONFIG_SECURITY_LOADPIN_VERITY` is enabled, but relies on dm-verity helper exports from `dm-verity-target.c`.

## Risks
Trust is granted only for singleton tables; stacked or multi-target mappings are rejected even if one layer is verity. Digest comparison is exact length and byte match. The trusted digest list is global and must be managed safely by its owner. Verity logging mode is rejected because corruption would not reliably fail closed for LoadPin purposes.

## Test/Build Signals
Build signal is `obj-$(CONFIG_SECURITY_LOADPIN_VERITY) += dm-verity-loadpin.o`. Runtime validation should cover null/non-DM devices, empty trusted list, multi-target DM tables, non-verity targets, verity targets in logging mode, matching trusted digests, and mismatched digest lengths/data.
