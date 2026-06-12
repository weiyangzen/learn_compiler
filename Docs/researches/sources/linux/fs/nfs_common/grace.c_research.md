# Research: sources/linux/fs/nfs_common/grace.c

## Purpose
This file implements shared lock/open grace-period tracking for lockd and NFSD across network namespaces. Grace periods temporarily restrict normal lock/open processing while clients reclaim state.

## Important APIs/data structures
- `locks_start_grace` adds a `struct lock_manager` to the namespace grace list.
- `locks_end_grace` removes it.
- `locks_in_grace` reports whether any lock manager is in grace.
- `opens_in_grace` reports whether any grace participant is blocking opens.
- `grace_net_ops` allocates a per-net `struct list_head`.

## Control flow
Module initialization registers per-net storage. A lock manager starts grace by adding itself to the namespace list under `grace_lock`; ending grace removes it and is intended to be idempotent. Query functions inspect the list, with open-specific queries checking `lm->block_opens`.

## Dependencies
The file depends on network namespace generic storage, `struct lock_manager` from file locking, spinlocks, module init/exit, and users in lockd/NFSD.

## Integration points
`nfsd/Kconfig` selects `GRACE_PERIOD` for NFSv4 server support. pNFS block layout code calls `locks_in_grace` before granting layouts. Lockd and NFSD use these helpers to coordinate recovery windows after restart.

## Risks
The global spinlock protects per-net lists; double start is warned and stale list entries at namespace exit are warned. Incorrect grace tracking can allow conflicting locks/layouts during reclaim or block normal operation indefinitely.

## Test/build signals
Build signal is `CONFIG_GRACE_PERIOD`. Runtime validation should start and end grace in init and non-init network namespaces, check `locks_in_grace`/`opens_in_grace`, and verify namespace teardown does not warn about non-empty grace lists.
