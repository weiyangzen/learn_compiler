# Research: sources/linux/fs/dlm/dlm_internal.h

## Purpose

`dlm_internal.h` is the central internal contract for the DLM implementation. It defines logging helpers, core lockspace/resource/lock data structures, wire packet formats, recovery flags, lock flags, userspace callback state, and debugfs stubs used across the DLM source files.

## Important APIs/data structures

- `struct dlm_ls` is the lockspace root: global id, lifetime counts, flags, kobject, LKB xarray, RSB rhashtable and slow lists, scan timer, waiters, orphans, membership, recovery state, request queue, masters list, directory dump list, callback workqueue, and local fake message/LKB storage.
- `struct dlm_rsb` represents a resource: resource name/hash, master and directory node ids, LVB state, grant/convert/wait queues, lookup list, rhashtable node, slow/scan/recovery/master list links, and RSB flags.
- `struct dlm_lkb` represents a lock: local and remote ids, node identity, modes, status, external/distributed/internal flags, wait-reply state, queue links, callback pointers, LVB pointer, user args, and refcount.
- `struct dlm_user_args`, `struct dlm_user_proc`, and `struct dlm_callback` define userspace lock ownership and callback delivery state.
- `struct dlm_header`, `struct dlm_message`, `struct dlm_rcom`, `struct dlm_opts`, and `union dlm_packet` define DLM wire formats.
- `struct rcom_status`, `struct rcom_config`, `struct rcom_slot`, and `struct rcom_lock` define recovery payloads.
- Inline helpers include `dlm_locking_stopped()`, `dlm_recovery_stopped()`, `dlm_no_directory()`, `dlm_iflags_val()`, `dlm_dflags_val()`, `dlm_sbflags_val()`, and setters for serialized flag fields.

## Control flow

This header does not execute a runtime flow, but it encodes the state transitions used by the implementation. LKBs move among waiting, granted, and convert states and are linked into RSB queues. RSBs move between active and inactive slow lists, can be hashed or tossed, and carry recovery flags that later grant or purge paths consume. Lockspaces coordinate normal operation and recovery through `LSFL_RUNNING`, `LSFL_RECOVER_*`, `ls_in_recovery`, `ls_recv_active`, and `ls_requestqueue`.

Wire control flow is also standardized here: all messages begin with `struct dlm_header`, command type selects `DLM_MSG` or `DLM_RCOM`, and message-specific type fields route to request, convert, unlock, cancel, lookup, recovery status, recovery names, or recovery lock handlers.

## Dependencies

The header pulls in UAPI DLM headers, Linux allocation, scheduling, locking, list, kobject, kref, rhashtable, mutex, xarray, uaccess, and random facilities. It includes `config.h` for runtime logging and configuration decisions. It declares the global `dlm_wq` and debugfs functions or no-op stubs depending on `CONFIG_DLM_DEBUG`.

## Integration points

- Every listed `.c` file uses `dlm_internal.h` as the shared vocabulary for lockspaces, resources, locks, messages, flags, and logging.
- `lock.c` relies on the queue layout and flag definitions for all lock state transitions.
- `dir.c` uses `struct dlm_ls`, `struct dlm_rsb`, and recovery status bits to rebuild directory records.
- `lockspace.c` allocates and initializes nearly every field in `struct dlm_ls`.
- `debug_fs.c` reads the structures directly to format debugfs output.

## Risks

- Many fields are protected by different locks (`res_lock`, `ls_rsbtbl_lock`, `ls_lkbxa_lock`, `ls_waiters_lock`, recovery semaphores); misuse creates races that the type system cannot catch.
- `res_nodeid` uses legacy semantics where `0` means local and `-1` means unknown, while `res_master_nodeid` uses normal node ids. Confusing them can break master resolution.
- Flag serialization helpers assume bit ranges remain aligned with UAPI constants; the `BUILD_BUG_ON()` for status-block flags catches only part of that contract.
- Wire structures are endian-tagged and flexible-array based; size and length validation must happen in each receiver.

## Test/build signals

Build signals include successful compilation across all DLM translation units and no structure-layout conflicts with UAPI headers. Runtime signals include correct lockspace creation, message parsing across versions, recovery state transitions, LKB/RSB refcount assertions not firing, and debugfs stubs compiling both with and without `CONFIG_DLM_DEBUG`.

