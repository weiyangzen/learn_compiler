# Research: sources/linux/fs/btrfs/sysfs.h

## Purpose
This header declares the Btrfs sysfs API used by the rest of the filesystem. It exposes feature-set identifiers, printable feature helpers, filesystem/device/qgroup sysfs lifecycle functions, allocation-space registration, read-policy parsing, and module init/exit hooks.

## Important APIs/data structures
The central data structure is `enum btrfs_feature_set`, with `FEAT_COMPAT`, `FEAT_COMPAT_RO`, `FEAT_INCOMPAT`, and `FEAT_MAX`. Public functions include `btrfs_printable_features()`, `btrfs_feature_set_name()`, fsid and mount add/remove helpers, device add/remove/update helpers, space-info and block-group registration helpers, qgroup add/delete helpers, `btrfs_sysfs_feature_update()`, `btrfs_kobject_uevent()`, `btrfs_read_policy_to_enum()`, and sysfs module initialization/exit. Experimental builds also expose read-policy module parameter helpers.

## Control flow
Other Btrfs modules include this header when they need to publish or withdraw objects from sysfs. Device discovery calls the fsid functions before mount-specific sysfs files are installed. Mount and unmount paths call mounted add/remove helpers. Allocation code registers space-info and block-group types as they appear. Qgroup code publishes global and per-qgroup directories when qgroups become active.

## Dependencies
The header depends only on basic kernel types and kobject declarations, while forward-declaring Btrfs types to avoid pulling large internal headers into every user. Its implementations live in `sysfs.c` and depend on full definitions of filesystem, device, block-group, space-info, and qgroup structures.

## Integration points
This is the compile-time contract between sysfs implementation and Btrfs core code. It is referenced by mount lifecycle code, volume/device code, block-group and space-info management, qgroup code, feature mutation code, and experimental read-policy setup.

## Risks
Because the header exports lifecycle functions for embedded kobjects, callers must observe the correct object lifetime and ordering. A mismatch between declarations here and conditional implementation blocks in `sysfs.c` can break builds for specific configs. The feature enum is also shared with feature-name and feature-mask logic, so additions must remain synchronized with implementation arrays.

## Test/build signals
Successful allmodconfig-style Btrfs builds are the primary signal. Config combinations with and without `CONFIG_BTRFS_EXPERIMENTAL` should compile because the experimental declarations are conditional. Runtime validation comes indirectly through sysfs creation/removal during mount, unmount, device updates, qgroup setup, and feature updates.
