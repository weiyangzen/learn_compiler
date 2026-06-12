# Research: sources/linux/fs/xfs/scrub/ialloc.c

## Purpose
`ialloc.c` scrubs the inode allocation btrees: the inobt and finobt. It validates record layout, sparse inode masks, free status, corresponding inode cluster buffers, and cross-references with finobt, inobt, rmap, refcount, and ownership data.

## Important APIs/Data Structures
`struct xchk_iallocbt` tracks total inodes seen plus expected sequencing for geometries where multiple records map one cluster. Public functions are `xchk_setup_ag_iallocbt`, `xchk_iallocbt`, `xchk_xref_is_not_inode_chunk`, and `xchk_xref_is_inode_chunk`.

## Control Flow
Setup enables intent drain when needed and initializes AG btree scrub state. The btree walker decodes each inobt/finobt record, validates alignment and masks, checks chunk ownership, reads inode clusters, compares free bits against cached or ondisk inode state, and performs reverse cross-references. After walking, it checks rmap-owned btree block counts and, for inobt, inode block ownership totals.

## Dependencies
This file depends on XFS inode allocation btree APIs, inode cluster mapping, AG setup, rmap ownership, scrub btree walkers, and cross-reference helpers for used space/shared/COW state.

## Integration Points
Inode, allocation, rmap, and repair scrubbers call `xchk_xref_is_inode_chunk` or `xchk_xref_is_not_inode_chunk` to validate extents against inode records. `ialloc_repair.c` uses `xchk_iallocbt` for revalidation.

## Risks
Sparse inode geometry is subtle: holemasks must represent full clusters, free masks must agree with inode contents, and big-block filesystems require ordered adjacent records. Busy uncached inode states may return `-EDEADLOCK` unless try-harder is set.

## Test/Build Signals
Tests should cover inobt and finobt independently, sparse and non-sparse inode filesystems, multiple-record clusters, finobt optionality, rmap-enabled cross-references, and corruption from mismatched free/hole masks.
