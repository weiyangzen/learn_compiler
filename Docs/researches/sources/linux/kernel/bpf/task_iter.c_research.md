# Research: sources/linux/kernel/bpf/task_iter.c

## Purpose

`task_iter.c` provides BPF iterator targets for tasks, task file descriptors, and task VMAs, plus kfunc iterator APIs for tasks, cgroup tasks, and per-VMA-locked task VMA walking. It lets BPF programs enumerate process-related kernel objects through seq_file-backed iterators or explicit kfunc iterator state.

## Important APIs/Data Structures

- Seq iterator private state:
  - `struct bpf_iter_seq_task_common` stores pid namespace, iterator type, target pid, and currently visited pid.
  - `struct bpf_iter_seq_task_info`, `struct bpf_iter_seq_task_file_info`, and `struct bpf_iter_seq_task_vma_info` extend the common state for task, file, and VMA traversal.
- BPF iterator contexts: `struct bpf_iter__task`, `struct bpf_iter__task_file`, and `struct bpf_iter__task_vma`.
- Registration objects: `task_reg_info`, `task_file_reg_info`, `task_vma_reg_info`, and their `struct bpf_iter_seq_info` descriptors.
- Helper/kfunc APIs:
  - `bpf_find_vma()` helper and `bpf_find_vma_proto`.
  - `bpf_iter_task_vma_new/next/destroy()`.
  - `bpf_iter_css_task_new/next/destroy()` when cgroups are enabled.
  - `bpf_iter_task_new/next/destroy()`.
- Per-CPU `mmap_unlock_work` provides deferred non-owner mmap unlock support for the VMA helper path.

## Control Flow

Attachment parsing in `bpf_iter_attach_task()` accepts at most one of tid, pid, or pidfd. It records whether iteration targets all tasks, one TID, or one thread group. `init_seq_pidns()` snapshots the caller's active pid namespace into seq private state, and `fini_seq_pidns()` releases it.

Task iteration uses `task_seq_get_next()` to locate the next task under RCU. It supports exact TID lookup, thread-group traversal through `task_group_seq_get_next()`, and all-task traversal through `find_ge_pid()`. The seq show path builds the BPF context and runs the attached iterator program; stop invokes the program once more with a null object when iteration ends.

Task-file iteration nests task traversal with `fget_task_next()`. It skips duplicate shared `files_struct` entries when requested, holds task and file references while exposing each result, and releases both in stop/next paths.

Task-VMA seq iteration walks tasks, takes `mm_users`, acquires `mmap_read_lock_killable()`, and finds VMAs. If the mmap lock becomes contended, it drops and reacquires the lock, using saved VMA start/end to resume without duplicating or skipping ranges where possible. Stop drops the mmap lock and mm/task references while preserving enough address state for resumed reads.

The kfunc VMA iterator allocates opaque state from `bpf_global_ma`, takes a task reference and mm reference via `alloc_lock` trylock, uses RCU maple-tree walking plus `lock_vma_under_rcu()` to find and lock VMAs, snapshots each VMA, references `vm_file`, and frees state in destroy. The generic task kfunc iterator walks all processes, all threads, or threads of one process with simple `next_task()` and `__next_thread()` progression.

## Dependencies

The file depends on pid namespaces, task and pid lookup helpers, file table helpers, mmap locking, maple-tree VMA iteration, BPF iterator registration, BTF IDs from `btf_tracing_ids`, cgroup task iteration under `CONFIG_CGROUPS`, and BPF memory allocation via `bpf_global_ma`.

## Integration Points

`task_iter_init()` registers the `task`, `task_file`, and `task_vma` iterator targets at late init and fills BTF IDs for verifier context typing. `syscall.c` reaches these targets through `BPF_LINK_CREATE` with `BPF_TRACE_ITER` and `BPF_ITER_CREATE`. The helper/kfuncs integrate with verifier BTF typing and callback invocation, allowing tracing programs to inspect task memory layout safely.

## Risks

Lifetime and locking are the major risks. Task, file, mm, VMA, and `vm_file` references must be balanced across seq start/next/stop paths and kfunc destroy paths. VMA iteration must avoid deadlock in IRQ-disabled contexts and must handle VMA removal or mutation between RCU lookup and lock acquisition. The seq VMA resume logic can skip or duplicate ranges if `prev_vm_start`/`prev_vm_end` handling regresses. `bpf_find_vma()` deliberately returns `-EBUSY` on lock contention or busy irq work, so callers must tolerate retry-style failures.

## Test/Build Signals

Useful signals include iterator selftests for all-task, TID, TGID, and pidfd attachment; task_file iteration over shared and unshared file tables; task_vma iteration under concurrent mmap changes; and kfunc iterator verifier tests for new/next/destroy pairing. Cgroup iterator tests are gated by `CONFIG_CGROUPS`, and per-VMA kfunc success requires `CONFIG_PER_VMA_LOCK`; otherwise `bpf_iter_task_vma_new()` should return `-EOPNOTSUPP`.
