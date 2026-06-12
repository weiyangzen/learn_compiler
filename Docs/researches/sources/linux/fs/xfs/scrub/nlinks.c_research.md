# Research: sources/linux/fs/xfs/scrub/nlinks.c

## Purpose
This file implements online scrub for inode link counts across the whole XFS filesystem. Link counts are treated as summary metadata, so the scrubber builds shadow counters by scanning metadata files, every inode, directory entries, and parent pointers, then compares the observed totals with each live inode's `i_nlink`.

## Important APIs/Data Structures
The main entry points are `xchk_setup_nlinks` and `xchk_nlinks`. Shadow state lives in `struct xchk_nlink_ctrs` from `nlinks.h`, with a sparse `xfarray` of `struct xchk_nlink` indexed by inode number. `xchk_nlinks_update_incore` updates parents, backrefs, and children under `xnc->lock`; `xchk_nlink_total` computes the effective nlink. The file uses `xchk_iscan` for live inode traversal and `xfs_dir_hook` to observe concurrent directory updates.

## Control Flow
Setup enables directory-entry filesystem gates, optionally prepares repair, allocates `xchk_nlink_ctrs`, and sets up filesystem scrub context. `xchk_nlinks_setup_scan` initializes the scan, creates the sparse counter array sized to possible inode numbers, and installs the directory update hook. Collection first counts superblock-rooted metadata files, then scans all inodes: directories are walked with `xchk_dir_walk`, non-directories only advance the scan cursor. Directory entries add parent counts, directory child counts, and, without parent-pointer support, dotdot backrefs. With parent pointers enabled, xattrs are walked to count true parent-pointer backrefs. Comparison walks allocated inodes and then any leftover shadow observations to catch links to missing or skipped inodes.

## Dependencies
This file depends on XFS inode scanning, directory walking, xattr walking, sparse arrays, repair tempfile detection, parent-pointer helpers, and scrub transaction helpers. It includes `scrub/readdir.h`, `scrub/listxattr.h`, `scrub/iscan.h`, `scrub/orphanage.h`, and `scrub/nlinks.h`.

## Integration Points
The scrub data is intentionally left alive through `sc->buf_cleanup` so `nlinks_repair.c` can reuse it. Directory live-update hooks mirror concurrent link changes into the shadow counters after an inode has been scanned. Parent pointer filesystems integrate through `xchk_xattr_walk` instead of relying only on dotdot entries.

## Risks
The main risks are incomplete datasets, concurrent directory mutation, zapped directory or attr forks, sparse-array offset overflow, and lock ordering between inode locks and the shadow counter lock. The code handles these by aborting the iscan, setting `XFS_SCRUB_OFLAG_INCOMPLETE`, and stopping comparisons before repair can trust bad data.

## Test/Build Signals
This code builds only in the XFS scrub path and is repair-aware through `CONFIG_XFS_ONLINE_REPAIR`. Runtime signals include `INCOMPLETE`, `CORRUPT`, warning flags for excessive link totals, tracepoints such as `trace_xchk_nlinks_*`, and failures from `xchk_xref_process_error`.
