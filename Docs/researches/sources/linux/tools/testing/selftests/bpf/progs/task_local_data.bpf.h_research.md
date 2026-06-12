# Research: sources/linux/tools/testing/selftests/bpf/progs/task_local_data.bpf.h

## Purpose

This file tests task-local storage behavior from BPF programs. It defines task-storage maps or supporting data structures and attaches to scheduler, syscall, LSM, or storage-recursion hooks to validate lookup, creation, deletion, and lifetime rules.

## Important APIs/Data Structures

- Functions/program labels: `tld_object_init`, `__tld_fetch_key`.
- BPF helpers/kfunc calls: `bpf_task_storage_get`, `bpf_for`, `bpf_strncmp`.
- Map definitions: `tld_data_map (BPF_MAP_TYPE_TASK_STORAGE)`, `tld_key_map (BPF_MAP_TYPE_TASK_STORAGE)`.
- Important structs/types referenced or declared include `tld_keys`, `task_struct`, `tld_object`, `tld_metadata`, `tld_meta_u`, `tld_data_u`, `tld_map_value`, `tld_uptr_dummy`.
- Compile-time configuration/macros visible in the file include `TLD_ROUND_MASK`, `TLD_ROUND_UP`, `TLD_MAX_DATA_CNT=(__PAGE_SIZE`, `TLD_NAME_LEN=62`, `TLD_KEY_MAP_CREATE_RETRY=10`, `tld_get_data`.

## Control Flow

- The attached program obtains the current `task_struct` when needed, performs task-storage get/delete operations, and updates counters or metadata used by the user-space test harness.
- The header initializes task-local-data objects and fetches keyed metadata by iterating local key arrays and comparing names with `bpf_strncmp`.

## Dependencies

- Direct includes: `errno.h`, `bpf/bpf_helpers.h`.
- Runtime helper/kfunc dependencies: `bpf_task_storage_get`, `bpf_for`, `bpf_strncmp`.
- Depends on task lifetime semantics and verifier reference tracking for `task_struct` pointers or task-local objects.

## Integration Points

- Libbpf discovers this file through its section names: `struct_ops`, `.maps`.
- User-space tests can configure or inspect map state through `tld_data_map (BPF_MAP_TYPE_TASK_STORAGE)`, `tld_key_map (BPF_MAP_TYPE_TASK_STORAGE)`.
- Integrates with task-local-storage tests that trigger syscalls, task exit, recursion, or LSM paths and inspect map-backed counters.

## Risks

- Task and storage lifetimes are reference-sensitive; missing releases, stale kptrs, or callbacks after map deletion are the main correctness hazards.
- Many paths intentionally target verifier edge cases, so helper availability and kernel version can affect expected load results.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Load signal: libbpf should load the object and create maps/programs corresponding to the section metadata without unexpected verifier diagnostics.
- Runtime signal: map counters, stored references, callback execution flags, and verifier logs confirm task lifetime behavior.
