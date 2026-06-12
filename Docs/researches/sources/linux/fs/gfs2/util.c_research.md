# Research: sources/linux/fs/gfs2/util.c

## Purpose
`util.c` provides GFS2-wide utility state and failure handling: slab cache globals, journal cleanliness checks, freeze glock helpers, withdraw sequencing, cluster offline uevents, assertion/consistency reporting, metadata validation failures, and I/O error reporting.

## Important APIs/data structures
Global caches include `gfs2_glock_cachep`, `gfs2_glock_aspace_cachep`, `gfs2_inode_cachep`, `gfs2_bufdata_cachep`, `gfs2_rgrpd_cachep`, `gfs2_quotad_cachep`, `gfs2_qadata_cachep`, and `gfs2_trans_cachep`; `gfs2_page_pool` is also exported. Public functions include `check_journal_clean`, `gfs2_freeze_lock_shared`, `gfs2_freeze_unlock`, `gfs2_lm`, `gfs2_withdraw_func`, `gfs2_withdraw`, assertion helpers, consistency helpers, metadata check helpers, and I/O error helpers.

## Control flow
`check_journal_clean` locks a journal glock in shared recover mode, validates journal size, reads the journal head, and requires an unmount flag for spectator safety. Withdraw begins by setting `SDF_WITHDRAWN`, logging a stack trace, and scheduling work. The work function sends an offline uevent to userspace, waits for helper status, coordinates lock-manager unmount ordering depending on device inactivity, clears journal live state, drains AIL transactions, marks the VFS superblock read-only, wakes log/quota waiters, and withdraws glock holders.

Assertion and consistency helpers print contextual messages, optionally dump glocks or rgrps, and withdraw or panic depending on mount error policy. Metadata/type/I/O helpers are thin reporting wrappers used by inline macros in `util.h`.

## Dependencies
The file depends on glocks, log, recovery, rgrp dumps, superblock/journal descriptors, kobject uevents, completion/wait APIs, kernel timing, and mount error policy. It uses tune values through `gfs2_tune_get`.

## Integration points
Nearly every GFS2 source includes the assertion and metadata check macros backed by this file. Superblock freeze uses the freeze glock helpers. Sysfs provides the withdraw helper completion consumed by `gfs2_offline_uevent`. Journal spectator mount and freeze-clean checks use `check_journal_clean`.

## Risks
Withdraw ordering is cluster-sensitive: if the shared device is still active, local caches must be drained before lock-manager unmount; if inactive, remote recovery can start earlier. Error policy can withdraw, deactivate, or panic, so callers must not use these helpers for benign conditions. The snapshot contains a duplicated `do_withdraw(sdp);` in one branch, which may be harmless behaviorally but is a source-review signal.

## Test/build signals
Build coverage should validate exported cache symbols and helper prototypes. Runtime signals include spectator mount refusal for dirty journals, freeze glock acquisition, sysfs-triggered withdraw, offline uevent helper completion, and expected warnings/withdraws when metadata magic/type checks fail.
