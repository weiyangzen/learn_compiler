# Research: sources/linux/tools/testing/selftests/bpf/progs/task_kfunc_failure.c

## Purpose

This file tests task-related BPF kfunc handling. It focuses on acquiring, releasing, exchanging, or rejecting referenced `task_struct` pointers across verifier-visible program paths.

## Important APIs/Data Structures

- Functions/program labels: `__msg`.
- BPF helpers/kfunc calls: `bpf_task_acquire`, `bpf_task_release`, `bpf_rcu_read_lock`, `bpf_rcu_read_unlock`, `bpf_kptr_xchg`, `bpf_probe_read_kernel`, `bpf_map_update_elem`, `bpf_map_lookup_elem`, `bpf_task_from_pid`, `bpf_task_from_vpid`, `bpf_strncmp`.
- Important structs/types referenced or declared include `task_struct`, `__tasks_kfunc_map_value`.

## Control Flow

- Programs attach mostly to task tracepoints or probes, acquire task references with task kfuncs, compare identities or PIDs, then release or exchange references through maps.
- Failure programs intentionally omit release, use references in the wrong context, double-release, store invalid pointers, or violate RCU/ownership rules so verifier messages can be asserted.

## Dependencies

- Direct includes: `vmlinux.h`, `bpf/bpf_tracing.h`, `bpf/bpf_helpers.h`, `bpf_misc.h`, `task_kfunc_common.h`.
- Runtime helper/kfunc dependencies: `bpf_task_acquire`, `bpf_task_release`, `bpf_rcu_read_lock`, `bpf_rcu_read_unlock`, `bpf_kptr_xchg`, `bpf_probe_read_kernel`, `bpf_map_update_elem`, `bpf_map_lookup_elem`, `bpf_task_from_pid`, `bpf_task_from_vpid`, `bpf_strncmp`.
- Depends on task lifetime semantics and verifier reference tracking for `task_struct` pointers or task-local objects.

## Integration Points

- Libbpf discovers this file through its section names: `license`, `tp_btf/task_newtask`, `kretprobe/free_task`, `lsm/task_free`, `fentry/__set_task_comm`.
- Integrates with task kfunc selftests that compare successful reference handling against deliberately rejected reference misuse.

## Risks

- This file may be intentionally unloadable or optional; treating a verifier rejection as a regression without checking the expected selftest outcome would be wrong.
- Task and storage lifetimes are reference-sensitive; missing releases, stale kptrs, or callbacks after map deletion are the main correctness hazards.
- Many paths intentionally target verifier edge cases, so helper availability and kernel version can affect expected load results.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Negative/optional-load signal: the harness is expected to assert a specific verifier message, attach failure, or optional program handling rather than simple success.
- Runtime signal: map counters, stored references, callback execution flags, and verifier logs confirm task lifetime behavior.
