# Research: sources/linux/tools/testing/selftests/bpf/progs/rcu_read_lock.c

## Purpose

`rcu_read_lock.c` is a BPF RCU read-side verifier coverage file in the BPF selftests. It builds BPF bytecode for `?lsm.s/bpf` and uses `BPF_MAP_TYPE_TASK_STORAGE` to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `.maps`, `?lsm.s/bpf`.
- Maps/data stores: `BPF_MAP_TYPE_TASK_STORAGE`.
- Callable/program entry points: `get_cgroup_id`, `task_succ`, `no_lock`, `two_regions`, `non_sleepable_1`, `non_sleepable_2`, `task_acquire`, `miss_lock`, `miss_unlock`, `non_sleepable_rcu_mismatch`, `inproper_sleepable_helper`, `BPF_PROG`, plus 22 more.
- Local types: `bpf_key`, `task_struct`.
- External/kfunc symbols: `bpf_lookup_user_key`, `bpf_task_acquire`.
- Observable globals: `key_serial`.

## Control Flow

At runtime the loader attaches the program sections (`?lsm.s/bpf`). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value. Optional sections prefixed with `?` are expected to be load-tested for either success or verifier rejection depending on the subtest. The main helper path includes `bpf_lookup_user_key`, `bpf_key_put`, `bpf_rcu_read_lock`, `bpf_rcu_read_unlock`, `bpf_task_acquire`, `bpf_task_release`, `bpf_get_current_task_btf`, `bpf_get_current_cgroup_id`, and additional BPF helpers.

## Dependencies

- Includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`, `bpf_tracing_net.h`, `bpf_misc.h`.
- BPF helpers/kfunc-style calls: `bpf_lookup_user_key`, `bpf_key_put`, `bpf_rcu_read_lock`, `bpf_rcu_read_unlock`, `bpf_task_acquire`, `bpf_task_release`, `bpf_get_current_task_btf`, `bpf_get_current_cgroup_id`, `bpf_task_storage_get`, `bpf_task_pt_regs`, `bpf_copy_from_user_task`, `bpf_get_prandom_u32`, `bpf_copy_from_user`, `bpf_copy_from_user_str`.
- The program depends on libbpf map-definition syntax, BTF typing, and kernel support for the listed map kinds.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`?lsm.s/bpf`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- Several paths are intentionally negative verifier cases; making them load successfully, or changing the expected diagnostic, can hide verifier regressions.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Verifier signal: expected-failure programs should fail with the annotated message or expected rejection path, while success companions continue to load.
- Map signal: userspace-visible maps should contain the expected counters, records, or scratch state after the test scenario, with no stale entries that break repeat runs.
