# Research: sources/linux/tools/testing/selftests/bpf/progs/task_work_fail.c

## Purpose

This file tests BPF task-work kfuncs. It schedules callback work on the current task from perf-event or syscall contexts and records whether map-backed task-work items run, fail verification, or survive stress patterns.

## Important APIs/Data Structures

- Functions/program labels: `process_work`, `__msg`.
- BPF helpers/kfunc calls: `bpf_copy_from_user_str`, `bpf_get_current_task_btf`, `bpf_map_lookup_elem`, `bpf_task_work_schedule_resume`.
- Map definitions: `hmap (BPF_MAP_TYPE_HASH)`, `arrmap (BPF_MAP_TYPE_ARRAY)`.
- Important structs/types referenced or declared include `elem`, `bpf_task_work`, `bpf_map`, `pt_regs`, `task_struct`.

## Control Flow

- The program looks up a map element containing `struct bpf_task_work`, schedules it on the current task, and the callback copies or records data when the task resumes or receives a signal.
- Negative programs place task-work scheduling in invalid map/context combinations or with invalid callback shapes to assert verifier rejection.

## Dependencies

- Direct includes: `vmlinux.h`, `string.h`, `stdbool.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`, `bpf_misc.h`.
- Runtime helper/kfunc dependencies: `bpf_copy_from_user_str`, `bpf_get_current_task_btf`, `bpf_map_lookup_elem`, `bpf_task_work_schedule_resume`.
- Depends on task lifetime semantics and verifier reference tracking for `task_struct` pointers or task-local objects.

## Integration Points

- Libbpf discovers this file through its section names: `license`, `.maps`, `perf_event`.
- User-space tests can configure or inspect map state through `hmap (BPF_MAP_TYPE_HASH)`, `arrmap (BPF_MAP_TYPE_ARRAY)`.
- Integrates with task-work selftests that schedule callbacks and observe completion through shared maps and callback-written state.

## Risks

- This file may be intentionally unloadable or optional; treating a verifier rejection as a regression without checking the expected selftest outcome would be wrong.
- Task and storage lifetimes are reference-sensitive; missing releases, stale kptrs, or callbacks after map deletion are the main correctness hazards.
- Many paths intentionally target verifier edge cases, so helper availability and kernel version can affect expected load results.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Negative/optional-load signal: the harness is expected to assert a specific verifier message, attach failure, or optional program handling rather than simple success.
- Runtime signal: map counters, stored references, callback execution flags, and verifier logs confirm task lifetime behavior.
