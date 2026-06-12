# Research: sources/linux/fs/xfs/libxfs/xfs_inode_buf.h

## Purpose
Declares inode buffer mapping, inode disk conversion, dinode verification, timestamp conversion, and extent-size validation interfaces shared by XFS inode code.

## Important APIs and Data Structures
Defines `struct xfs_imap`, which records the disk block, length, and byte offset for an inode chunk. Declares `xfs_imap_to_bp`, `xfs_dinode_calc_crc`, `xfs_inode_to_disk`, `xfs_inode_from_disk`, `xfs_dinode_verify`, `xfs_dinode_verify_metadir`, `xfs_inode_validate_extsize`, `xfs_inode_validate_cowextsize`, `xfs_inode_encode_bigtime`, `xfs_inode_from_disk_ts`, and `xfs_dinode_good_version`.

## Control Flow
There is no standalone runtime flow beyond inline helpers. `xfs_inode_encode_bigtime` converts an in-core timestamp to the bigtime scalar format, and `xfs_dinode_good_version` gates acceptable inode versions on whether the mount supports v3 inodes.

## Dependencies
The header depends on XFS core types such as `struct xfs_mount`, `struct xfs_trans`, `struct xfs_buf`, `struct xfs_dinode`, `xfs_timestamp_t`, `xfs_lsn_t`, and `xfs_failaddr_t`, plus bigtime conversion helpers and nanosecond constants.

## Integration Points
Included by inode loading, inode flushing, buffer verifier, repair, and validation code. The `xfs_imap` contract connects inode allocation/mapping code to buffer IO. The verifier declarations are used wherever disk inode contents must be checked before trust.

## Risks
Changing `struct xfs_imap` or the function prototypes breaks inode IO callers. The version helper is a compact compatibility gate, so incorrect logic can allow unsupported disk inode versions or reject valid old formats.

## Test and Build Signals
Build failures in inode IO, recovery, or verifier code are primary signals. Runtime coverage comes indirectly from inode lookup, inode flush, CRC verification, and filesystems with or without v3 inode support.
