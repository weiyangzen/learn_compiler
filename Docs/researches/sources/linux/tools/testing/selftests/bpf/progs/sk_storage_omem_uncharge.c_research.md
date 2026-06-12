# Research: sources/linux/tools/testing/selftests/bpf/progs/sk_storage_omem_uncharge.c

## Purpose

`sk_storage_omem_uncharge.c` is a socket storage/protocol memory accounting coverage file in the BPF selftests. It builds BPF bytecode for `fexit/bpf_sk_storage_free`, `fentry/inet6_sock_destruct` and uses `BPF_MAP_TYPE_SK_STORAGE` to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `.maps`, `fexit/bpf_sk_storage_free`, `fentry/inet6_sock_destruct`.
- Maps/data stores: `BPF_MAP_TYPE_SK_STORAGE`.
- Callable/program entry points: `BPF_PROG`, `bpf_sk_storage_free`, `inet6_sock_destruct`.
- Local types: none declared in this file.
- Observable globals: `cookie_found`, `cookie`, `omem`.

## Control Flow

At runtime the loader attaches the program sections (`fexit/bpf_sk_storage_free`, `fentry/inet6_sock_destruct`). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value. The main helper path includes `bpf_sk_storage_get`.

## Dependencies

- Includes: `vmlinux.h`, `bpf_tracing_net.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`, `bpf/bpf_core_read.h`.
- BPF helpers/kfunc-style calls: `bpf_sk_storage_get`.
- The program depends on libbpf map-definition syntax, BTF typing, and kernel support for the listed map kinds.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`fexit/bpf_sk_storage_free`, `fentry/inet6_sock_destruct`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- The main risk is accidentally changing the verifier surface: program section names, map definitions, global symbols, or helper call order are often what the userspace test asserts.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Runtime signal: the corresponding userspace selftest should attach the program, exercise the kernel hook, and observe the expected map/global/perf/ringbuf state changes.
- Map signal: userspace-visible maps should contain the expected counters, records, or scratch state after the test scenario, with no stale entries that break repeat runs.
