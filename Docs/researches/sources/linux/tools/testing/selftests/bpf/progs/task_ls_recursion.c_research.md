# Research: sources/linux/tools/testing/selftests/bpf/progs/task_ls_recursion.c

## Purpose

This file tests task-local storage behavior from BPF programs. It defines task-storage maps or supporting data structures and attaches to scheduler, syscall, LSM, or storage-recursion hooks to validate lookup, creation, deletion, and lifetime rules.

## Important APIs/Data Structures

- Functions/program labels: `BPF_PROG`.
- BPF helpers/kfunc calls: `bpf_get_current_task_btf`, `bpf_task_storage_get`, `bpf_task_storage_delete`.
- Map definitions: `map_a (BPF_MAP_TYPE_TASK_STORAGE)`, `map_b (BPF_MAP_TYPE_TASK_STORAGE)`.
- Important structs/types referenced or declared include `task_struct`, `pt_regs`.
- Compile-time configuration/macros visible in the file include `EBUSY=16`.

## Control Flow

- The attached program obtains the current `task_struct` when needed, performs task-storage get/delete operations, and updates counters or metadata used by the user-space test harness.
- One hook runs during local-storage update while another syscall hook triggers storage operations, probing recursion protection and deadlock avoidance.

## Dependencies

- Direct includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`.
- Runtime helper/kfunc dependencies: `bpf_get_current_task_btf`, `bpf_task_storage_get`, `bpf_task_storage_delete`.
- Depends on task lifetime semantics and verifier reference tracking for `task_struct` pointers or task-local objects.

## Integration Points

- Libbpf discovers this file through its section names: `license`, `.maps`, `fentry/bpf_local_storage_update`, `tp_btf/sys_enter`.
- User-space tests can configure or inspect map state through `map_a (BPF_MAP_TYPE_TASK_STORAGE)`, `map_b (BPF_MAP_TYPE_TASK_STORAGE)`.
- Integrates with task-local-storage tests that trigger syscalls, task exit, recursion, or LSM paths and inspect map-backed counters.

## Risks

- Task and storage lifetimes are reference-sensitive; missing releases, stale kptrs, or callbacks after map deletion are the main correctness hazards.
- Many paths intentionally target verifier edge cases, so helper availability and kernel version can affect expected load results.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Load signal: libbpf should load the object and create maps/programs corresponding to the section metadata without unexpected verifier diagnostics.
- Runtime signal: map counters, stored references, callback execution flags, and verifier logs confirm task lifetime behavior.
