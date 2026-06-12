# Research: sources/linux/ipc/util.c

## Purpose

`ipc/util.c` provides the shared implementation for System V IPC identifier management, permission checks, namespace/proc initialization, and common `msgget`/`semget`/`shmget` lookup/create behavior. It centralizes IDR allocation, key lookup through `rhashtable`, RCU/refcount lifetime handling, and `/proc/sysvipc` iteration.

## Important APIs and Data Structures

- `ipc_init()` creates `/proc/sysvipc` and initializes semaphores, message queues, and shared memory at `device_initcall` time.
- `ipc_init_ids()` initializes an `ipc_ids` set: usage counters, sequence state, `rwsem`, key hash table, IDR, max/last indices, and checkpoint restore state.
- `ipc_addid()` installs a new `kern_ipc_perm` into the IDR and optional key hash, initializes owner credentials, refcount, spinlock, deletion state, sequence, and ID.
- `ipc_rmid()` removes an object from IDR/hash, marks it deleted, decrements usage, and recalculates `max_idx` when needed.
- `ipcget()` dispatches common get semantics to private creation or public key lookup/create.
- `ipcperms()` performs DAC-style IPC permission checks, audit object logging, `CAP_IPC_OWNER` override checks, and LSM permission checks.
- `ipcctl_obtain_check()` is shared by IPC control paths that need object lookup, audit logging, and owner/admin permission validation.
- `ipc_rcu_getref()` and `ipc_rcu_putref()` manage RCU-delayed object release.
- Under `CONFIG_PROC_FS`, `ipc_init_proc_interface()` and the `seq_operations` expose IPC objects in procfs.

Key internal helpers include `ipc_findkey()`, `ipc_idr_alloc()`, `ipc_check_perms()`, `ipc_kht_remove()`, `ipc_search_maxidx()`, and `sysvipc_find_ipc()`.

## Control Flow

Initialization runs through `ipc_init()`, then each namespace-specific IPC subsystem calls `ipc_init_ids()` for its identifier tables. Object creation enters through `ipcget()`: `IPC_PRIVATE` keys take `ids->rwsem` for writing and call the subsystem `getnew` operation, while public keys take the write lock, search `key_ht`, and either create, reject `IPC_EXCL`, run subsystem-specific checks, or return the existing ID after permission checks.

`ipc_addid()` is the core insertion path. It preloads IDR memory, locks the new object under RCU, assigns credentials, allocates an IDR index cyclically or from checkpoint restore state, computes sequence/id values, inserts the object into the key hash for non-private keys, and leaves the object locked on success. Removal through `ipc_rmid()` requires both the namespace table write lock and object spinlock, deletes IDR/hash entries, marks the object invalid for racing readers, and updates cached maximum index.

Procfs iteration takes `ids->rwsem` for reading, maps seq positions to IDR indices, locks each object under RCU while showing it, then unlocks in `next()`/`stop()`.

## Dependencies

This file depends on IDR, RCU, spinlocks, rwsems, `rhashtable`, procfs/seq_file, kernel credentials, namespaces, LSM hooks, audit helpers, and System V IPC subsystem entry points. Compile-time behavior changes with `CONFIG_PROC_FS`, `CONFIG_CHECKPOINT_RESTORE`, `CONFIG_ARCH_WANT_IPC_PARSE_VERSION`, and IPC-related namespace/sysctl configuration.

## Integration Points

Message queues, semaphores, and shared memory provide `ipc_ops` callbacks consumed by `ipcget()`. IPC namespace code owns the `ipc_ids` arrays initialized here. Audit integration is via `audit_ipc_obj()` and `audit_ipc_set_perm()`. LSM integration is via `security_ipc_permission()` and subsystem `associate` callbacks. Procfs consumers register show callbacks through `ipc_init_proc_interface()`.

## Risks

The major risk is lock ordering and object lifetime: callers must follow the documented combination of `ids->rwsem`, RCU read-side sections, and `kern_ipc_perm.lock`. ID allocation must publish sequence values before the IDR pointer becomes visible, and removal must mark `deleted` so racing lockless lookups do not operate on stale objects. Errors after partial insertion require full teardown rather than simple freeing because other paths may have observed the object. Extended IPCMNI mode reduces sequence bits, so stale-ID detection depends on correct sequence cycling.

## Test and Build Signals

Build coverage comes from `CONFIG_SYSVIPC`, procfs, checkpoint restore, compatibility IPC, and architecture IPC version parsing variants. Runtime signals include successful `msgget`/`semget`/`shmget` create/lookup/removal behavior, correct `/proc/sysvipc/*` output, permission denials through DAC/LSM paths, and absence of RCU or lockdep warnings under concurrent create/remove/read workloads.
