# Research: sources/linux/fs/quota/quota_v2.c

## Purpose
`quota_v2.c` implements VFS quota formats v2 revision 0 and revision 1. It validates v2 headers, reads and writes quota-file metadata, converts v2 disk records to generic memory dquots, and delegates trie storage to `quota_tree.c`.

## Important APIs/data structures
The file registers `v2r0_quota_format` as `QFMT_VFS_V0` and `v2r1_quota_format` as `QFMT_VFS_V1`, both using `v2_format_ops`. It uses `struct v2_disk_dqheader`, `struct v2_disk_dqinfo`, `struct v2r0_disk_dqblk`, `struct v2r1_disk_dqblk`, `struct qtree_mem_dqinfo`, and `struct qtree_fmt_operations`.

## Control flow
Quota-on calls `v2_check_quota_file`, then `v2_read_file_info`, which reads the header, verifies version compatibility, reads the info block, allocates `qtree_mem_dqinfo`, sets limits and tree geometry, chooses v2r0 or v2r1 record callbacks, and sanity-checks block/free-list bounds. Dquot reads and writes take `dqio_sem`, save `memalloc_nofs`, and call `qtree_read_dquot` or `qtree_write_dquot`. Writes take the semaphore for write only when a new tree entry must be allocated. Release can delete empty fake records, and get-next-id delegates to the tree walker.

## Dependencies
The file depends on `quota_tree.c`, `quotaio_v2.h`, VFS quota format registration, superblock quota I/O, endian conversion, `dqio_sem`, and generic dquot state from `dquot.c`.

## Integration points
It is the format layer between generic dquot operations and the v2 on-disk trie. `dquot.c` calls `read_dqblk`, `commit_dqblk`, `release_dqblk`, `write_file_info`, `free_file_info`, and `get_next_id`; `quota_tree.c` calls the v2r0/v2r1 conversion callbacks to interpret leaf entries.

## Risks
The file must preserve on-disk compatibility for two revisions. v2r0 stores several limits as 32-bit quota blocks, while v2r1 expands limits and counts to 64-bit fields. All-zero entry handling is special-cased by encoding an otherwise empty record with `dqb_itime = 1`, so changing unused-entry detection can lose records. Header and free-list bounds protect against corrupted quota files but need broad test coverage.

## Test/build signals
Build signals are module registration for both format ids. Runtime tests should cover v2r0 and v2r1 quota files, project quota magic/version handling, limit values near 32-bit and signed 64-bit maxima, new dquot insertion, fake dquot deletion, metadata persistence, and `Q_GETNEXTQUOTA`.
