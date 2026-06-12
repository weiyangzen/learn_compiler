# Research: sources/linux/tools/testing/selftests/bpf/progs/task_work_stress.c

## Purpose

This file tests BPF task-work kfuncs. It schedules callback work on the current task from perf-event or syscall contexts and records whether map-backed task-work items run, fail verification, or survive stress patterns.

## Important APIs/Data Structures

- Functions/program labels: `process_work`, `schedule_task_work`, `delete_task_work`.
- BPF helpers/kfunc calls: `bpf_ktime_get_ns`, `bpf_map_lookup_elem`, `bpf_map_update_elem`, `bpf_task_work_schedule_signal`, `bpf_get_current_task_btf`, `bpf_get_prandom_u32`, `bpf_map_delete_elem`.
- Map definitions: `hmap (BPF_MAP_TYPE_HASH)`.
- Important structs/types referenced or declared include `elem`, `bpf_task_work`, `bpf_map`.
- Compile-time configuration/macros visible in the file include `ENTRIES=128`.

## Control Flow

- The program looks up a map element containing `struct bpf_task_work`, schedules it on the current task, and the callback copies or records data when the task resumes or receives a signal.
- Stress paths choose keys, update or delete map entries, and schedule signal task work repeatedly to exercise races around map lifetime and callback execution.

## Dependencies

- Direct includes: `vmlinux.h`, `string.h`, `stdbool.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`, `bpf_misc.h`.
- Runtime helper/kfunc dependencies: `bpf_ktime_get_ns`, `bpf_map_lookup_elem`, `bpf_map_update_elem`, `bpf_task_work_schedule_signal`, `bpf_get_current_task_btf`, `bpf_get_prandom_u32`, `bpf_map_delete_elem`.
- Depends on task lifetime semantics and verifier reference tracking for `task_struct` pointers or task-local objects.

## Integration Points

- Libbpf discovers this file through its section names: `license`, `.maps`, `syscall`.
- User-space tests can configure or inspect map state through `hmap (BPF_MAP_TYPE_HASH)`.
- Integrates with task-work selftests that schedule callbacks and observe completion through shared maps and callback-written state.

## Risks

- Task and storage lifetimes are reference-sensitive; missing releases, stale kptrs, or callbacks after map deletion are the main correctness hazards.
- Many paths intentionally target verifier edge cases, so helper availability and kernel version can affect expected load results.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Load signal: libbpf should load the object and create maps/programs corresponding to the section metadata without unexpected verifier diagnostics.
- Runtime signal: map counters, stored references, callback execution flags, and verifier logs confirm task lifetime behavior.
