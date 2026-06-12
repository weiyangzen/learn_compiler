# Research: sources/linux/tools/testing/selftests/bpf/progs/task_kfunc_success.c

## Purpose

This file tests task-related BPF kfunc handling. It focuses on acquiring, releasing, exchanging, or rejecting referenced `task_struct` pointers across verifier-visible program paths.

## Important APIs/Data Structures

- Functions/program labels: `is_test_kfunc_task`, `test_acquire_release`, `BPF_PROG`, `lookup_compare_pid`, `is_pid_lookup_valid`, `test_task_from_vpid_current`, `test_task_from_vpid_invalid`.
- BPF helpers/kfunc calls: `bpf_task_acquire`, `bpf_task_acquire___one`, `bpf_task_acquire___two`, `bpf_task_acquire___three`, `bpf_testmod_test_mod_kfunc`, `bpf_get_current_pid_tgid`, `bpf_ksym_exists`, `bpf_task_release`, `bpf_get_current_task_btf`, `bpf_kptr_xchg`, `bpf_obj_new`, `bpf_obj_drop`, `bpf_probe_read_kernel`, `bpf_rcu_read_lock`, `bpf_rcu_read_unlock`, `bpf_task_from_pid`, `bpf_strncmp`, `bpf_task_from_vpid`.
- Important structs/types referenced or declared include `task_struct`, `__tasks_kfunc_map_value`.

## Control Flow

- Programs attach mostly to task tracepoints or probes, acquire task references with task kfuncs, compare identities or PIDs, then release or exchange references through maps.
- Success cases close every reference path and use optional-module kfunc checks where needed before returning verifier-acceptable status.

## Dependencies

- Direct includes: `vmlinux.h`, `bpf/bpf_tracing.h`, `bpf/bpf_helpers.h`, `../bpf_experimental.h`, `task_kfunc_common.h`.
- Runtime helper/kfunc dependencies: `bpf_task_acquire`, `bpf_task_acquire___one`, `bpf_task_acquire___two`, `bpf_task_acquire___three`, `bpf_testmod_test_mod_kfunc`, `bpf_get_current_pid_tgid`, `bpf_ksym_exists`, `bpf_task_release`, `bpf_get_current_task_btf`, `bpf_kptr_xchg`, `bpf_obj_new`, `bpf_obj_drop`, `bpf_probe_read_kernel`, `bpf_rcu_read_lock`, `bpf_rcu_read_unlock`, `bpf_task_from_pid`, `bpf_strncmp`, `bpf_task_from_vpid`.
- Depends on task lifetime semantics and verifier reference tracking for `task_struct` pointers or task-local objects.

## Integration Points

- Libbpf discovers this file through its section names: `license`, `tp_btf/task_newtask`, `syscall`.
- Integrates with task kfunc selftests that compare successful reference handling against deliberately rejected reference misuse.

## Risks

- Task and storage lifetimes are reference-sensitive; missing releases, stale kptrs, or callbacks after map deletion are the main correctness hazards.
- Many paths intentionally target verifier edge cases, so helper availability and kernel version can affect expected load results.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Load signal: libbpf should load the object and create maps/programs corresponding to the section metadata without unexpected verifier diagnostics.
- Runtime signal: map counters, stored references, callback execution flags, and verifier logs confirm task lifetime behavior.
