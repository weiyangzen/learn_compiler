# Research: sources/linux/fs/nilfs2/sysfs.h

## Purpose
This header declares the typed sysfs attribute wrappers and subgroup storage used by NILFS2 sysfs support. It centralizes macro definitions so `sysfs.c` can define many similar read-only and read-write attributes without repeating boilerplate.

## Important APIs and Data Structures
- `NILFS_ROOT_GROUP_NAME` defines the root sysfs directory name, `nilfs2`.
- `struct nilfs_sysfs_dev_subgroups` stores kobjects and completion objects for the device subgroups: `superblock`, `segctor`, `mounted_snapshots`, `checkpoints`, and `segments`.
- `NILFS_KOBJ_ATTR_STRUCT`, `NILFS_DEV_ATTR_STRUCT`, and `NILFS_CP_ATTR_STRUCT` generate typed attribute structs with `struct attribute` plus typed `show` and `store` callbacks.
- `NILFS_ATTR`, `NILFS_RO_ATTR`, `NILFS_RW_ATTR`, and group-specific wrappers define static attribute instances with consistent permissions.
- `NILFS_*_ATTR_LIST()` macros expose each generated attribute as a `struct attribute *` entry for attribute arrays.

## Control Flow
The header does not run control flow directly. Its macros shape `sysfs.c`: an attribute is declared with a group-specific macro, placed into an attribute pointer array with `NILFS_*_ATTR_LIST()`, and then attached to a kobject type through `ATTRIBUTE_GROUPS()` or an explicit `attribute_group`.

## Dependencies
It includes `<linux/sysfs.h>` and assumes declarations for `struct the_nilfs`, `struct nilfs_root`, `struct kobject`, `struct kobj_attribute`, and `struct completion` are visible through consumers. It is tightly coupled to the object layout in `the_nilfs.h`, because subgroup storage and snapshot kobjects are embedded in NILFS runtime structures.

## Integration Points
`sysfs.c` consumes every macro and `struct nilfs_sysfs_dev_subgroups`. `the_nilfs.h` forward-declares `struct nilfs_sysfs_dev_subgroups` and embeds a pointer to it in `struct the_nilfs`, allowing the runtime NILFS object to own the per-device sysfs subgroup storage without including this header.

## Risks
The macros encode naming conventions: a declaration such as `NILFS_SUPERBLOCK_RO_ATTR(sb_write_time)` requires a matching function named `nilfs_superblock_sb_write_time_show`. A typo produces compile-time failures, but changing callback signatures or struct names requires coordinated macro updates. The subgroup struct must stay synchronized with `sysfs.c`'s generated create/delete functions.

## Test/Build Signals
The main signal is compiler coverage: if attribute names, callback signatures, generated symbol names, or subgroup fields drift, NILFS2 sysfs compilation fails. Runtime validation is indirect through the sysfs tree created by `sysfs.c`.
