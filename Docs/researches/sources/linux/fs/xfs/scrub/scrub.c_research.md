# Research: sources/linux/fs/xfs/scrub/scrub.c

## Purpose
This file is the online scrub and repair ioctl orchestrator. It validates user requests, maps scrub types to setup/check/repair operations, manages the lifetime of `struct xfs_scrub`, retries operations that require stronger locking or defer-op draining, records health and statistics, and implements single and vectored scrub ioctls.

## Important APIs/data structures
The central table is `meta_scrub_ops[]`, indexed by `XFS_SCRUB_TYPE_*`, with `struct xchk_meta_ops` entries naming setup, scrub, repair, optional repair evaluation, feature predicate, and expected input type. `struct xfs_scrub` is allocated per operation and holds mount, ioctl metadata, inode, transaction, temp file, buffers, AG/rtgroup state, health masks, and retry flags. Public ioctl handlers are `xfs_ioc_scrub_metadata` and `xfs_ioc_scrubv_metadata`; internal dispatch is `xfs_scrub_metadata`.

## Control flow
`xfs_scrub_metadata` rejects shutdown/norecovery mounts, validates flags and type-specific fields, allocates `sc`, optionally takes freeze protection for repair, runs setup, executes the scrub or repair-eval callback, updates health, and invokes `xrep_attempt` when repair was requested and needed. `-EDEADLOCK` triggers teardown and retry with `XCHK_TRY_HARDER`; `-ECHRNG` triggers retry with `XCHK_NEED_DRAIN`. Teardown cancels or commits transactions, unlocks/releases inodes, drops temp/orphanage state, frees buffers/xfiles, and disables live-update gates.

## Dependencies
The file depends on all scrub/repair implementations named in `meta_scrub_ops`, common setup/health/repair helpers, stats helpers, xfile/tempfile/orphanage support, VFS copy-to/from-user, mount write protection, and XFS feature predicates such as `xfs_has_rmapbt`, `xfs_has_parent`, and realtime feature checks.

## Integration points
This is the bridge from userspace `XFS_IOC_SCRUB_METADATA` and scrubv requests to individual scrubbers. It also feeds `stats.c`, emits tracepoints from `trace.h`, and coordinates online repair by calling temp file cleanup and orphanage release during teardown.

## Risks
Input validation must match the semantics of each scrub type or callers can scrub the wrong object. Teardown has many ownership paths: transaction state, inode locks, temp files, and subordinate scrub contexts must be restored without leaking locks or losing output flags. Retry paths must preserve user-visible results while clearing transient state.

## Test/build signals
Compile-time coverage is provided by the `BUILD_BUG_ON` that ties `meta_scrub_ops` to `XFS_SCRUB_TYPE_NR` and by feature-guarded stubs in headers. Runtime signals include ioctl return codes, scrub output flags, `xchk_start`/`xchk_done` tracepoints, retry counters in stats, and scrubv barrier cancellation behavior.
