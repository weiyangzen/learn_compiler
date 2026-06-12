# Research: sources/linux/fs/quota/quota_v1.c

## Purpose
`quota_v1.c` implements support for the old VFS quota file format. It provides format callbacks for fixed-array quota files indexed directly by user or group id and registers the format as `QFMT_VFS_OLD`.

## Important APIs/data structures
The module defines `v1_format_ops` with `check_quota_file`, `read_file_info`, `write_file_info`, `read_dqblk`, and `commit_dqblk`. The on-disk structure is `struct v1_disk_dqblk` from `quotaio_v1.h`, and the offset helper is `v1_dqoff(id)`. Conversion helpers translate between 1024-byte quota blocks and byte counts in `struct mem_dqblk`.

## Control flow
During quota-on, `v1_check_quota_file` verifies file size alignment and rejects files that look like newer v2 quota files. `v1_read_file_info` reads the root id record as the storage location for grace times and fills max limits. `v1_read_dqblk` reads the fixed array slot for the requested id, converts it to memory form, and marks all-zero limits as fake. `v1_commit_dqblk` writes the slot back; for root user/group dquots it stores global grace times in the record before writing.

## Dependencies
The file depends on the generic quota format registry in `dquot.c`, superblock `quota_read`/`quota_write`, endian and quota helpers, `dqio_sem`, `memalloc_nofs_save`, and v1/v2 disk header definitions for format detection.

## Integration points
`dquot.c` discovers this format through `register_quota_format`, then calls the callbacks when quota is enabled with `QFMT_VFS_OLD`. `quota.c` can set `DQF_ROOT_SQUASH` only for this format through generic info APIs.

## Risks
The format is architecture-sensitive because `unsigned long` time fields differ in width across 32-bit and 64-bit builds. It supports only user and group magics in the v2 rejection check, not project quota. The fixed array layout can create very large sparse quota files for high ids, and root record overloading for grace times is compatibility-sensitive.

## Test/build signals
Build signals are module registration and use of `QFMT_VFS_OLD`. Runtime tests should cover enabling old-format user/group quotas, reading and writing limits, global grace-time persistence, rejection of v2 files, and behavior on 32-bit/compat kernels if supported.
