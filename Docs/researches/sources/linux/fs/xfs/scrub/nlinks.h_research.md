# Research: sources/linux/fs/xfs/scrub/nlinks.h

## Purpose
This header defines the shared in-memory state and counter format used by live inode link-count scrub and repair.

## Important APIs/Data Structures
`struct xchk_nlink_ctrs` holds scrub context, the sparse `xfarray` of counters, a mutex, collection and comparison `xchk_iscan` instances, a directory hook, an orphanage adoption request, and a reusable `xfs_name` buffer. `struct xchk_nlink` stores observed parent links, directory backrefs, child directory links, and state flags. `xchk_nlink_total` calculates the effective link count from observed parent and child counts, adding the directory dot link when appropriate.

## Control Flow
The header itself has no runtime control flow beyond `xchk_nlink_total`. `nlinks.c` fills and compares the counters; `nlinks_repair.c` reads the same counters to update inode state and possibly move orphaned files to the orphanage.

## Dependencies
The structures depend on `xfarray`, `xchk_iscan`, `xfs_dir_hook`, `xrep_adoption`, `xfs_name`, and VFS inode mode/link-count helpers. The header assumes XFS scrub and online repair type definitions are already available through included users.

## Integration Points
The flags distinguish records written by collection, scanned by comparison, and dirtied by repair. The shared `xchk_nlink_ctrs` object is passed through `sc->buf`, allowing a scrub operation to hand its live observations directly to repair.

## Risks
Counter values are `xfs_nlink_t`, but callers can observe larger totals; `xchk_nlink_total` returns `uint64_t` so overflow and pinned-link thresholds can be detected outside the header. Flag misuse could cause repair to trust uninitialized or stale records.

## Test/Build Signals
Compile-time signals include type availability and the inline helper's dependency on directory mode checks. Runtime validation is provided by users in `nlinks.c` and `nlinks_repair.c`, especially comparisons against `XFS_MAXLINK` and `XFS_NLINK_PINNED`.
