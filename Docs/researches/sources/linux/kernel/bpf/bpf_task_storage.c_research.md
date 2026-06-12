# Research: sources/linux/kernel/bpf/bpf_task_storage.c

## Purpose

This file implements BPF local storage for `task_struct` owners. It provides map operations for task storage maps keyed by pidfd from syscall context, helper functions for BPF programs that operate on task pointers, and teardown support when a task exits.

## Important APIs/Data Structures

- `DEFINE_BPF_STORAGE_CACHE(task_cache)` creates the cache used by task local storage maps.
- `task_storage_ptr()` returns the address of `task->bpf_storage`, allowing generic local-storage code to attach storage to a task owner.
- `task_storage_lookup()` wraps generic `bpf_local_storage_lookup()` for task owners and task storage maps.
- `bpf_task_storage_free()` destroys all local storage attached to a task during task teardown.
- `bpf_pid_task_storage_lookup_elem()`, `bpf_pid_task_storage_update_elem()`, and `bpf_pid_task_storage_delete_elem()` implement userspace map operations where the key is a pidfd.
- `bpf_task_storage_get()` and `bpf_task_storage_delete()` are BPF helpers operating directly on `struct task_struct *`.
- `task_storage_map_ops` registers allocation, free, lookup, update, delete, BTF checking, memory usage, and owner-storage-pointer callbacks.

## Control Flow

- Map allocation and freeing delegate to generic BPF local-storage helpers with the task storage cache.
- Userspace lookup reads an integer pidfd key, converts it with `pidfd_get_pid()`, expects to run under RCU, resolves the `task_struct` with `pid_task()`, looks up local storage, drops the pid reference, and returns the value data or NULL.
- Userspace update follows the same pidfd-to-task resolution, rejects `BPF_F_LOCK` updates for values containing `BPF_UPTR`, then calls `bpf_local_storage_update()` with `true` for syscall/update context.
- Userspace delete resolves the pidfd to a task and calls the internal `task_storage_delete()` helper, which looks up storage without caching and unlinks the storage element.
- The BPF `bpf_task_storage_get` helper requires BPF RCU protection, rejects invalid flags and NULL tasks, returns existing storage if present, and only creates new storage when the task has a nonzero usage refcount and `BPF_LOCAL_STORAGE_GET_F_CREATE` is set.
- The BPF delete helper requires BPF RCU protection, rejects NULL tasks, and removes the storage element for the given task and map.
- Task teardown calls `bpf_task_storage_free()`, which RCU-dereferences `task->bpf_storage` and destroys the generic local-storage container if present.

## Dependencies

- The file depends on PID and task APIs, RCU and BPF RCU helpers, BTF IDs for `task_struct`, generic BPF local-storage infrastructure, BPF map ops, verifier helper prototype definitions, and task reference counting.
- The pidfd map operations depend on `pidfd_get_pid()`, `put_pid()`, and `pid_task()` to convert userspace keys to live task objects.
- Value restrictions depend on BTF record metadata, specifically checking for `BPF_UPTR` fields when `BPF_F_LOCK` is requested.

## Integration Points

- Userspace accesses task storage maps through standard BPF map syscalls, using a pidfd integer as the key. Iteration is unsupported through `map_get_next_key`.
- BPF tracing or LSM-style programs can use `bpf_task_storage_get_proto` and `bpf_task_storage_delete_proto` when they have a `struct task_struct *` argument accepted by the verifier.
- The generic local-storage subsystem owns most allocation, lookup, update, unlink, BTF validation, and memory accounting behavior; this file supplies the task-specific owner pointer and lifetime hooks.
- Task exit or cleanup paths integrate through `bpf_task_storage_free()` to prevent storage from outliving its owning task.

## Risks

- The map operations assume they are called in an RCU read-side critical section and warn if not. Calling them without RCU protection can make `pid_task()` lifetime assumptions invalid.
- Creation in the BPF helper is guarded by `refcount_read(&task->usage)`. Bypassing that would risk attaching new storage to a task that is already being freed.
- pidfd lookup can fail or resolve to no task, so callers must handle `ERR_PTR` errors, NULL lookup results, and `-ENOENT`.
- `BPF_F_LOCK` is rejected for values containing `BPF_UPTR`; relaxing this would need careful synchronization and pointer-safety reasoning.
- Generic local-storage behavior is shared with other owner types, so changes to callback contracts or map metadata expectations can affect task storage indirectly.

## Test/Build Signals

- Build signal: the file must compile with task BTF tracing IDs, generic local-storage helpers, pidfd APIs, and BPF RCU helpers available.
- Map syscall signal: lookup, update, and delete should work for a valid pidfd and return appropriate errors for invalid pidfds, exited tasks, and unsupported key iteration.
- Helper signal: BPF programs should be able to get existing task storage, create with `BPF_LOCAL_STORAGE_GET_F_CREATE` only for live referenced tasks, and delete storage by task pointer.
- Teardown signal: task exit should destroy attached storage without leaks or use-after-free under concurrent RCU-protected lookups.
- Validation signal: updates using `BPF_F_LOCK` with `BPF_UPTR` fields should be rejected with `-EOPNOTSUPP`.
