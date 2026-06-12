# Research: sources/linux/tools/testing/selftests/bpf/progs/strncmp_test.c

## Purpose

`strncmp_test.c` is a string helper/kfunc verifier and benchmark coverage file in the BPF selftests. It builds BPF bytecode for `?tp/syscalls/sys_enter_nanosleep` and uses no maps to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `?tp/syscalls/sys_enter_nanosleep`.
- Maps/data stores: none declared in this file.
- Callable/program entry points: `do_strncmp`, `strncmp_bad_not_const_str_size`, `strncmp_bad_writable_target`, `strncmp_bad_not_null_term_target`.
- Local types: none declared in this file.
- Observable globals: `target`, `str`, `cmp_ret`, `target_pid`, `no_str_target`, `writable_target`.

## Control Flow

At runtime the loader attaches the program sections (`?tp/syscalls/sys_enter_nanosleep`). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value. Optional sections prefixed with `?` are expected to be load-tested for either success or verifier rejection depending on the subtest. The main helper path includes `bpf_get_current_pid_tgid`, `bpf_strncmp`.

## Dependencies

- Includes: `stdbool.h`, `linux/types.h`, `linux/bpf.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`.
- BPF helpers/kfunc-style calls: `bpf_get_current_pid_tgid`, `bpf_strncmp`.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`?tp/syscalls/sys_enter_nanosleep`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- Several paths are intentionally negative verifier cases; making them load successfully, or changing the expected diagnostic, can hide verifier regressions.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Verifier signal: expected-failure programs should fail with the annotated message or expected rejection path, while success companions continue to load.
