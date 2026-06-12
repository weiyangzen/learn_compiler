# Research: sources/linux/fs/xfs/scrub/scrub.h

## Purpose
This header defines the core state and contracts shared by XFS online scrub and repair code. It centralizes scrub operation typing, relaxation/termination behavior, memory allocation policy, the per-operation context, subordinate scrub contexts, and prototypes for metadata scrubbers and cross-reference helpers.

## Important APIs/data structures
`struct xchk_relax` and `xchk_maybe_relax` implement rate-limited `cond_resched` plus fatal-signal termination. `struct xchk_meta_ops` describes one scrub type. `struct xchk_ag` and `struct xchk_rt` hold per-AG and realtime-group buffers/cursors. `struct xfs_scrub` is the top-level context carrying mount, ioctl metadata, current transaction, target inode, temp inode, work buffers, xfile state, lock flags, health masks, retry flags, and AG/RT state. `struct xfs_scrub_subord` wraps a nested scrub context.

## Control flow
Callers initialize `sc->relax` with `INIT_XCHK_RELAX`, then long-running loops call `xchk_should_terminate` to convert fatal signals into `-EINTR`. Dispatch code uses `enum xchk_type` and `struct xchk_meta_ops` to decide acceptable ioctl fields and required setup. Individual scrubbers are declared here so `scrub.c` can build the operation table.

## Dependencies
The header assumes XFS core types such as `struct xfs_mount`, `struct xfs_inode`, `struct xfs_trans`, btree cursors, realtime groups, and ioctl metadata. It also depends on scheduler/time globals (`jiffies`, `HZ`, `current`) and conditional build options such as `CONFIG_XFS_RT` and `CONFIG_XFS_QUOTA`.

## Integration points
Every listed implementation file includes this header for `struct xfs_scrub`, `XCHK_GFP_FLAGS`, termination checks, operation prototypes, and feature stubs. `xfarray.h` reuses `struct xchk_relax` in sort state.

## Risks
Because `struct xfs_scrub` owns many resources, mismatched lock flags or stale buffer cleanup hooks can cause leaks, double unlocks, or transaction misuse. The conditional stubs must return `xchk_nothing` or no-ops consistently so scrub type dispatch remains valid across build configurations.

## Test/build signals
Build signals include successful compilation under realtime/quota enabled and disabled configurations. Runtime signals include long scrub operations yielding without soft lockups and fatal signals causing clean `-EINTR` exits through `xchk_should_terminate`.
