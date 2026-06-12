# Research: sources/linux/fs/lockd/procfs.c

## Purpose
`procfs.c` provides optional procfs controls for lockd. It exposes `/proc/fs/lockd/nlm_end_grace`, allowing reads of grace-period state and privileged writes to end the current namespace's NLM grace period.

## Important APIs/Data Structures
The file defines `nlm_end_grace_write()`, `nlm_end_grace_read()`, `lockd_end_grace_proc_ops`, `lockd_create_procfs()`, and `lockd_remove_procfs()`. It uses `struct lockd_net` and its `lockd_manager` field to query or end grace.

## Control Flow
Reads look up the current task's network namespace, return `Y\n` when the lock manager grace list is empty and `N\n` otherwise, and use `simple_read_from_buffer()`. Writes use `simple_transaction_get()` to accept one input per open; values starting with `Y`, `y`, or `1` call `locks_end_grace()`, while other inputs return `-EINVAL`. Init creates `/proc/fs/lockd` and the `nlm_end_grace` entry; exit removes both.

## Dependencies
The file depends on procfs, module init/exit annotations, network namespace access through `current->nsproxy`, `net_generic()` and `lockd_net_id`, VFS lock-manager APIs, and simple buffer/transaction helpers from `libfs.c`.

## Integration Points
The Makefile includes this file only with `CONFIG_PROC_FS`. Lockd module/service initialization calls `lockd_create_procfs()` and teardown calls `lockd_remove_procfs()`. Grace state is shared with normal lockd service and net namespace state.

## Risks
The proc entry acts on the caller's current network namespace, so namespace context matters. `simple_transaction_get()` allows only one write per open; callers must reopen for repeated writes. Permission bits expose write only to owner root, but procfs setup must preserve that. Partial or empty writes are rejected.

## Test/Build Signals
Signals include builds with `CONFIG_PROC_FS`, presence of `/proc/fs/lockd/nlm_end_grace`, read output during and after grace, successful writes of `Y`, `y`, or `1`, rejection of other inputs, and cleanup on module unload.
