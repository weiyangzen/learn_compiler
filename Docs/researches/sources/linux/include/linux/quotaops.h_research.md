# Research: sources/linux/include/linux/quotaops.h

## Purpose
This header exposes the operational VFS quota helper API used by filesystems and inode operations to initialize, charge, reserve, transfer, sync, and disable quotas.

## Important APIs/data structures
Flags include `DQUOT_SPACE_WARN`, `DQUOT_SPACE_RESERVE`, and `DQUOT_SPACE_NOFAIL`. `sb_dqopt()` accesses `super_block::s_dquot`; `is_quota_modification()` detects inode attribute changes that may require quota transfer. Under `CONFIG_QUOTA`, it declares dquot lifecycle, allocation/free, quota on/off, sync, get/set state, get/set dqblk, and transfer functions. Inline wrappers convert blocks to bytes using `inode->i_blkbits` and mark inodes dirty when charges change.

## Control flow
Quota-aware filesystem operations typically call `dquot_initialize()`, then allocation or reservation helpers before changing storage usage. Successful charge helpers mark the inode dirty. Free and reclaim helpers reverse charges. Attribute ownership changes use `dquot_transfer()`. Mount/remount paths call quota load, suspend, resume, sync, or off helpers.

## Dependencies
It includes `linux/fs.h` and relies on `struct super_block`, `struct inode`, `struct iattr`, `struct mnt_idmap`, `struct dquot`, and the quota structures from `quota.h`.

## Integration points
The header is the main quota entry point for filesystems. It also integrates with generic file open when quotas are disabled and with `dquot_operations`/`quotactl_ops` implementations when quotas are enabled.

## Risks
The disabled-config stubs still update `i_blocks` byte accounting for non-reservation operations; callers must not assume all quota helpers become pure no-ops. Reservation, preallocation, and nofail flags have different dirtying and warning semantics, so using the wrong wrapper can undercharge or over-warn.

## Test/build signals
Build both quota-enabled and disabled configurations. Runtime signals include file allocation/free accounting, preallocation and reservation paths, chown/chgrp/project-ID transfers, quota sync/writeback, and filesystem behavior when quota support is compiled out.
