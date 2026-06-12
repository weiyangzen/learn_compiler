# Research: sources/linux/tools/testing/selftests/bpf/progs/sk_bypass_prot_mem.c

## Purpose

`sk_bypass_prot_mem.c` is a socket storage/protocol memory accounting coverage file in the BPF selftests. It builds BPF bytecode for `fentry/tcp_init_sock`, `fentry/udp_init_sock`, `cgroup/sock_create` and uses no maps to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `fentry/tcp_init_sock`, `fentry/udp_init_sock`, `cgroup/sock_create`.
- Maps/data stores: none declared in this file.
- Callable/program entry points: `drain_memory_per_cpu_fw_alloc`, `get_memory_allocated`, `fentry_init_sock`, `BPF_PROG`, `sock_create`, `fentry_tcp_init_sock`, `fentry_udp_init_sock`.
- Local types: `sk_prot`.
- Observable globals: `nr_cpus`.

## Control Flow

At runtime the loader attaches the program sections (`fentry/tcp_init_sock`, `fentry/udp_init_sock`, `cgroup/sock_create`). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value. The main helper path includes `bpf_per_cpu_ptr`, `bpf_core_cast`, `bpf_loop`, `bpf_setsockopt`, `bpf_getsockopt`, `bpf_set_retval`.

## Dependencies

- Includes: `bpf_tracing_net.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`, `errno.h`.
- BPF helpers/kfunc-style calls: `bpf_per_cpu_ptr`, `bpf_core_cast`, `bpf_loop`, `bpf_setsockopt`, `bpf_getsockopt`, `bpf_set_retval`.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`fentry/tcp_init_sock`, `fentry/udp_init_sock`, `cgroup/sock_create`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- The main risk is accidentally changing the verifier surface: program section names, map definitions, global symbols, or helper call order are often what the userspace test asserts.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Runtime signal: the corresponding userspace selftest should attach the program, exercise the kernel hook, and observe the expected map/global/perf/ringbuf state changes.
