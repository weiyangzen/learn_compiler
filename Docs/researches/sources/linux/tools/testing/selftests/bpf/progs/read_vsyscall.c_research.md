# Research: sources/linux/tools/testing/selftests/bpf/progs/read_vsyscall.c

## Purpose

`read_vsyscall.c` is a vsyscall address probe-read coverage file in the BPF selftests. It builds BPF bytecode for no attach section beyond maps/license and uses no maps to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: none declared in this file.
- Maps/data stores: none declared in this file.
- Callable/program entry points: `do_probe_read`, `do_copy_from_user`.
- Local types: none declared in this file.
- Observable globals: `target_pid`, `read_ret`.

## Control Flow

At runtime the loader attaches the program sections (none). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value. The main helper path includes `bpf_copy_from_user_str`, `bpf_copy_from_user_task_str`, `bpf_get_current_pid_tgid`, `bpf_probe_read_kernel`, `bpf_probe_read_kernel_str`, `bpf_probe_read`, `bpf_probe_read_str`, `bpf_probe_read_user`, and additional BPF helpers.

## Dependencies

- Includes: `vmlinux.h`, `linux/types.h`, `bpf/bpf_helpers.h`, `bpf_misc.h`.
- BPF helpers/kfunc-style calls: `bpf_copy_from_user_str`, `bpf_copy_from_user_task_str`, `bpf_get_current_pid_tgid`, `bpf_probe_read_kernel`, `bpf_probe_read_kernel_str`, `bpf_probe_read`, `bpf_probe_read_str`, `bpf_probe_read_user`, `bpf_probe_read_user_str`, `bpf_copy_from_user`, `bpf_copy_from_user_task`, `bpf_get_current_task_btf`.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (map-only or include-only definitions) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- CO-RE offsets and probe reads are sensitive to kernel or userspace structure layout changes and must stay bounded.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Runtime signal: the corresponding userspace selftest should attach the program, exercise the kernel hook, and observe the expected map/global/perf/ringbuf state changes.
