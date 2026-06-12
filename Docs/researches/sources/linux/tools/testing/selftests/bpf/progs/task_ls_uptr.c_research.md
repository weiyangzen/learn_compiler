# Research: sources/linux/tools/testing/selftests/bpf/progs/task_ls_uptr.c

## Purpose

This file tests task-local storage behavior from BPF programs. It defines task-storage maps or supporting data structures and attaches to scheduler, syscall, LSM, or storage-recursion hooks to validate lookup, creation, deletion, and lifetime rules.

## Important APIs/Data Structures

- Functions/program labels: `on_enter`.
- BPF helpers/kfunc calls: `bpf_task_from_pid`, `bpf_task_release`, `bpf_cgroup_release`, `bpf_get_current_task_btf`, `bpf_task_storage_get`, `bpf_kptr_xchg`.
- Map definitions: `datamap (BPF_MAP_TYPE_TASK_STORAGE)`.
- Important structs/types referenced or declared include `task_struct`, `cgroup`, `value_type`, `user_data`.

## Control Flow

- The attached program obtains the current `task_struct` when needed, performs task-storage get/delete operations, and updates counters or metadata used by the user-space test harness.
- The program combines task storage with user-pointer/kptr-bearing values and releases task or cgroup references after storage access.

## Dependencies

- Direct includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `uptr_test_common.h`.
- Runtime helper/kfunc dependencies: `bpf_task_from_pid`, `bpf_task_release`, `bpf_cgroup_release`, `bpf_get_current_task_btf`, `bpf_task_storage_get`, `bpf_kptr_xchg`.
- Depends on task lifetime semantics and verifier reference tracking for `task_struct` pointers or task-local objects.

## Integration Points

- Libbpf discovers this file through its section names: `.maps`, `tp_btf/sys_enter`, `license`.
- User-space tests can configure or inspect map state through `datamap (BPF_MAP_TYPE_TASK_STORAGE)`.
- Integrates with task-local-storage tests that trigger syscalls, task exit, recursion, or LSM paths and inspect map-backed counters.

## Risks

- Task and storage lifetimes are reference-sensitive; missing releases, stale kptrs, or callbacks after map deletion are the main correctness hazards.
- Many paths intentionally target verifier edge cases, so helper availability and kernel version can affect expected load results.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Load signal: libbpf should load the object and create maps/programs corresponding to the section metadata without unexpected verifier diagnostics.
- Runtime signal: map counters, stored references, callback execution flags, and verifier logs confirm task lifetime behavior.
