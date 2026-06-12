# Research: sources/linux/tools/testing/selftests/bpf/progs/percpu_alloc_array.c

## Purpose

`percpu_alloc_array.c` is a per-CPU allocator and verifier coverage file in the BPF selftests. It builds BPF bytecode for `?fentry/bpf_fentry_test1`, `?fentry/bpf_fentry_test2`, `?fentry/bpf_fentry_test3`, `?fentry/bpf_fentry_test4`, `?fentry.s/bpf_fentry_test1` and uses `BPF_MAP_TYPE_ARRAY`, `BPF_MAP_TYPE_PERCPU_ARRAY`, `BPF_MAP_TYPE_PERCPU_CGROUP_STORAGE` to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `.maps`, `?fentry/bpf_fentry_test1`, `?fentry/bpf_fentry_test2`, `?fentry/bpf_fentry_test3`, `?fentry/bpf_fentry_test4`, `?fentry.s/bpf_fentry_test1`, `cgroup_skb/egress`.
- Maps/data stores: `BPF_MAP_TYPE_ARRAY`, `BPF_MAP_TYPE_PERCPU_ARRAY`, `BPF_MAP_TYPE_PERCPU_CGROUP_STORAGE`.
- Callable/program entry points: `BPF_PROG`, `cgroup_egress`, `test_array_map_1`, `test_array_map_2`, `test_array_map_3`, `test_array_map_4`, `test_array_map_10`, `test_percpu_array`.
- Local types: `val_t`, `elem`.
- Observable globals: `my_pid`.

## Control Flow

At runtime the loader attaches the program sections (`?fentry/bpf_fentry_test1`, `?fentry/bpf_fentry_test2`, `?fentry/bpf_fentry_test3`, `?fentry/bpf_fentry_test4`, `?fentry.s/bpf_fentry_test1`, `cgroup_skb/egress`). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value. Optional sections prefixed with `?` are expected to be load-tested for either success or verifier rejection depending on the subtest. The main helper path includes `bpf_rcu_read_lock`, `bpf_rcu_read_unlock`, `bpf_map_lookup_elem`, `bpf_percpu_obj_new`, `bpf_kptr_xchg`, `bpf_percpu_obj_drop`, `bpf_per_cpu_ptr`, `bpf_get_current_pid_tgid`, and additional BPF helpers.

## Dependencies

- Includes: `bpf_experimental.h`.
- BPF helpers/kfunc-style calls: `bpf_rcu_read_lock`, `bpf_rcu_read_unlock`, `bpf_map_lookup_elem`, `bpf_percpu_obj_new`, `bpf_kptr_xchg`, `bpf_percpu_obj_drop`, `bpf_per_cpu_ptr`, `bpf_get_current_pid_tgid`, `bpf_for`, `bpf_this_cpu_ptr`, `bpf_map_update_elem`, `bpf_get_local_storage`.
- The program depends on libbpf map-definition syntax, BTF typing, and kernel support for the listed map kinds.
- It also depends on experimental BPF kfunc support for typed kernel objects, collection nodes, or lock primitives.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`?fentry/bpf_fentry_test1`, `?fentry/bpf_fentry_test2`, `?fentry/bpf_fentry_test3`, `?fentry/bpf_fentry_test4`, `?fentry.s/bpf_fentry_test1`, `cgroup_skb/egress`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- Several paths are intentionally negative verifier cases; making them load successfully, or changing the expected diagnostic, can hide verifier regressions.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Verifier signal: expected-failure programs should fail with the annotated message or expected rejection path, while success companions continue to load.
- Map signal: userspace-visible maps should contain the expected counters, records, or scratch state after the test scenario, with no stale entries that break repeat runs.
