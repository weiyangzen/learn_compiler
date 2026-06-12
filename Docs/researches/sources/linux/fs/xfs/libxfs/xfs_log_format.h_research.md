# Research: sources/linux/fs/xfs/libxfs/xfs_log_format.h

## Purpose
Defines the on-disk XFS log format, including physical log record headers, transaction headers, log item type codes, inode and buffer log item formats, deferred intent/done item formats, quota log formats, inode creation records, and attr intent records.

## Important APIs and Data Structures
Key structures include `struct xlog_rec_header`, `struct xlog_op_header`, `struct xfs_trans_header`, `struct xfs_inode_log_format`, `struct xfs_log_dinode`, `struct xfs_buf_log_format`, intent/done formats for EFI/EFD, RUI/RUD, CUI/CUD, BUI/BUD, XMI/XMD, dquot and quotaoff formats, `struct xfs_icreate_log`, and attr intent/done formats. Important helpers include `xlog_assign_lsn`, `xlog_get_cycle`, `xfs_ilog_fbroot`, `xfs_ilog_fext`, `xfs_ilog_fdata`, `xfs_blft_to_flags`, and variable-size log format size helpers.

## Control Flow
This header has limited inline logic. LSN helpers pack and unpack cycle/block values. Buffer log type helpers encode type values into `blf_flags`. Size helpers compute total bytes for variable-length intent records. The rest is declarative format specification consumed by logging and recovery.

## Dependencies
The file depends on core XFS scalar types, endian annotations, UUIDs, feature predicates for log version record shifts, inode fork constants, attr flags, quota flags, and bmbt/rmap/refcount intent semantics.

## Integration Points
All transaction logging code and log recovery code share these structures as the compatibility contract for journal contents. `xfs_ondisk.h` checks many of these structure sizes and offsets. Inode flush and recovery rely on `xfs_log_dinode` mirroring `xfs_dinode` layout. Deferred operation recovery uses the intent and done item formats by type code.

## Risks
These are persistent journal ABI definitions; changing layout, alignment, type codes, or logged flag meanings can make dirty logs unrecoverable. Several formats carry 32-bit and 64-bit variants to preserve architecture compatibility. Some fields are host-endian by design, so conversion code must know the exact format.

## Test and Build Signals
Build signals include static checks in `xfs_ondisk.h` and successful compilation of log item users. Runtime validation includes log recovery of dirty filesystems, replay of all intent/done item families, inode log replay across architectures, buffer dirty bitmap replay, and quota/attr recovery.
