# Research: sources/linux/tools/testing/selftests/bpf/progs/read_cgroupfs_xattr.c

## Purpose

`read_cgroupfs_xattr.c` is a cgroupfs xattr read helper coverage file in the BPF selftests. It builds BPF bytecode for `lsm.s/file_open` and uses no maps to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `lsm.s/file_open`.
- Maps/data stores: none declared in this file.
- Callable/program entry points: `BPF_PROG`, `test_file_open`.
- Local types: none declared in this file.
- Observable globals: `target_pid`, `xattr_value`, `found_value_a`, `found_value_b`.

## Control Flow

At runtime the loader attaches the program sections (`lsm.s/file_open`). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value. The main helper path includes `bpf_get_current_cgroup_id`, `bpf_get_current_pid_tgid`, `bpf_rcu_read_lock`, `bpf_cgroup_from_id`, `bpf_rcu_read_unlock`, `bpf_dynptr_from_mem`, `bpf_for_each`, `bpf_cgroup_read_xattr`, and additional BPF helpers.

## Dependencies

- Includes: `vmlinux.h`, `bpf/bpf_tracing.h`, `bpf/bpf_helpers.h`, `bpf/bpf_core_read.h`, `bpf_experimental.h`.
- BPF helpers/kfunc-style calls: `bpf_get_current_cgroup_id`, `bpf_get_current_pid_tgid`, `bpf_rcu_read_lock`, `bpf_cgroup_from_id`, `bpf_rcu_read_unlock`, `bpf_dynptr_from_mem`, `bpf_for_each`, `bpf_cgroup_read_xattr`, `bpf_strncmp`, `bpf_cgroup_release`.
- It also depends on experimental BPF kfunc support for typed kernel objects, collection nodes, or lock primitives.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`lsm.s/file_open`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- The main risk is accidentally changing the verifier surface: program section names, map definitions, global symbols, or helper call order are often what the userspace test asserts.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Runtime signal: the corresponding userspace selftest should attach the program, exercise the kernel hook, and observe the expected map/global/perf/ringbuf state changes.
