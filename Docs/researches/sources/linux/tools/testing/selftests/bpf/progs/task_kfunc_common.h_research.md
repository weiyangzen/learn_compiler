# Research: sources/linux/tools/testing/selftests/bpf/progs/task_kfunc_common.h

## Purpose

This header supplies shared task-kfunc map/value definitions and helper routines used by task kfunc success and failure programs.

## Important APIs/Data Structures

- Functions/program labels: `tasks_kfunc_map_insert`.
- BPF helpers/kfunc calls: `bpf_task_acquire`, `bpf_task_release`, `bpf_task_from_pid`, `bpf_task_from_vpid`, `bpf_rcu_read_lock`, `bpf_rcu_read_unlock`, `bpf_probe_read_kernel`, `bpf_map_lookup_elem`, `bpf_map_update_elem`, `bpf_map_delete_elem`, `bpf_kptr_xchg`.
- Map definitions: `__tasks_kfunc_map (BPF_MAP_TYPE_HASH)`.
- Important structs/types referenced or declared include `__tasks_kfunc_map_value`, `task_struct`.

## Control Flow

- Programs attach mostly to task tracepoints or probes, acquire task references with task kfuncs, compare identities or PIDs, then release or exchange references through maps.
- The header helper performs map lookup/update and kptr exchange patterns that companion programs reuse to store task references consistently.

## Dependencies

- Direct includes: `errno.h`, `vmlinux.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`.
- Runtime helper/kfunc dependencies: `bpf_task_acquire`, `bpf_task_release`, `bpf_task_from_pid`, `bpf_task_from_vpid`, `bpf_rcu_read_lock`, `bpf_rcu_read_unlock`, `bpf_probe_read_kernel`, `bpf_map_lookup_elem`, `bpf_map_update_elem`, `bpf_map_delete_elem`, `bpf_kptr_xchg`.
- Depends on task lifetime semantics and verifier reference tracking for `task_struct` pointers or task-local objects.

## Integration Points

- Libbpf discovers this file through its section names: `.maps`.
- User-space tests can configure or inspect map state through `__tasks_kfunc_map (BPF_MAP_TYPE_HASH)`.
- Integrates with task kfunc selftests that compare successful reference handling against deliberately rejected reference misuse.

## Risks

- Task and storage lifetimes are reference-sensitive; missing releases, stale kptrs, or callbacks after map deletion are the main correctness hazards.
- Many paths intentionally target verifier edge cases, so helper availability and kernel version can affect expected load results.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Load signal: libbpf should load the object and create maps/programs corresponding to the section metadata without unexpected verifier diagnostics.
- Runtime signal: map counters, stored references, callback execution flags, and verifier logs confirm task lifetime behavior.
