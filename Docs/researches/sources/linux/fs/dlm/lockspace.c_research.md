# Research: sources/linux/fs/dlm/lockspace.c

## Purpose

`lockspace.c` manages DLM lockspace lifecycle. It creates the sysfs control surface, starts and stops global communication threads, allocates and initializes `struct dlm_ls`, joins and leaves userspace-managed lockspace groups through uevents, tracks lockspace references, and frees all per-lockspace state on release.

## Important APIs/data structures

- Module lifecycle: `dlm_lockspace_init()` and `dlm_lockspace_exit()` create/remove the global `dlm` kset.
- Lookup/refcount APIs: `dlm_find_lockspace_global()`, `dlm_find_lockspace_local()`, `dlm_find_lockspace_device()`, and `dlm_put_lockspace()`.
- Creation APIs: `dlm_new_lockspace()` for filesystem/kernel users and `dlm_new_user_lockspace()` for user-device lockspaces.
- Release APIs: `dlm_release_lockspace()` and `dlm_stop_lockspaces()`.
- Sysfs attributes are represented by `struct dlm_attr` and include `control`, `event_done`, `id`, `nodir`, `recover_status`, and `recover_nodeid`.
- Global state includes `ls_count`, `ls_lock`, `lslist`, `lslist_lock`, and `dlm_kset`.

## Control flow

Initialization creates a `kset` named `dlm` with uevent support. Lockspace creation enters `__dlm_new_lockspace()` under `ls_lock`; the first lockspace starts midcomms via `threads_start()`. `new_lockspace()` validates name, LVB length, daemon availability, cluster name, duplicate lockspaces, and flags. A new `struct dlm_ls` is allocated, initialized, added to `lslist`, and populated with RSB table, LKB xarray, waiters, orphans, membership lists, recovery state, request queue, masters list, directory dump list, scan timer, callback worker state, and recovery buffer.

After initialization, `new_lockspace()` starts callback handling and `dlm_recoverd`, waits for recovery locking to be established, registers the lockspace kobject, sends an online uevent, waits for userspace control to complete the join and trigger recovery, then creates debugfs files.

Release starts in `dlm_release_lockspace()`, which validates the option, looks up the lockspace, and serializes release under `ls_lock`. `release_lockspace()` checks for busy locks when requested, updates create counts, deregisters the device, sends an offline uevent unless suppressed, stops recovery and callbacks, shuts down timers and midcomms when appropriate, removes the lockspace from `lslist`, deletes debugfs files, frees recovery/member/requestqueue state, and queues delayed `free_lockspace()` work to destroy the LKB xarray and RSB rhashtable.

Sysfs control flows are direct: writing `control` stops or starts the lockspace, writing `event_done` wakes the uevent wait, writing `id` changes the global id, and writing `nodir` enables no-directory mode.

## Dependencies

The file depends on Linux module and kobject/sysfs infrastructure. Internal dependencies include `member.h`, `recoverd.h`, `dir.h`, `midcomms.h`, `config.h`, `memory.h`, `lock.h`, `recover.h`, `requestqueue.h`, `user.h`, and `ast.h`. It uses allocation helpers, DLM recovery daemon start/stop, midcomms startup/shutdown/stop, callback worker start/stop, member clearing, requestqueue purge, debugfs creation, and device deregistration.

## Integration points

- `lock.c` relies on lockspace initialization for RSB/LKB storage, timers, recovery semaphores, waiters, and membership fields.
- Userspace `dlm_controld` is integrated through kobject uevents and sysfs `event_done`.
- The user-device layer finds lockspaces by device minor and deregisters devices during release.
- Debugfs is created only after successful join and removed during release.
- Recovery daemon and midcomms lifetimes are tied to lockspace creation and release.

## Risks

- Creation has many partially initialized states; each failure label must free exactly the resources already initialized.
- `ls_create_count`, `ls_count`, and `lslist_lock` coordinate duplicate opens, active users, and final removal; incorrect updates can leak or prematurely free lockspaces.
- Release must not free lockspace structures while receive, recovery, callback, timer, or user-device paths can still reference them.
- The uevent flow waits for userspace to write `event_done`; missing userspace control can block creation or release.
- `DLM_RELEASE_UNUSED` is treated similarly to no-locks for local non-IV locks, with a TODO noting future behavior.

## Test/build signals

Build signals include sysfs/kobject compilation, midcomms/recoverd/callback dependencies resolving, and debugfs stubs matching configuration. Runtime signals include first-lockspace midcomms start, duplicate lockspace open behavior, successful online/offline uevents, recovery completion before returning from creation, busy release returning `-EBUSY`, final lockspace release shutting down midcomms, and delayed free completing without RSB/LKB leaks.

