# Research: sources/linux/tools/testing/selftests/bpf/progs/nested_trust_failure.c

## Purpose

`nested_trust_failure.c` is a nested trusted pointer verifier coverage file in the BPF selftests. It builds BPF bytecode for `tp_btf/task_newtask`, `tp_btf/tcp_probe` and uses `BPF_MAP_TYPE_SK_STORAGE` to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `.maps`, `tp_btf/task_newtask`, `tp_btf/tcp_probe`.
- Maps/data stores: `BPF_MAP_TYPE_SK_STORAGE`.
- Callable/program entry points: `BPF_PROG`, `test_invalid_nested_user_cpus`, `test_invalid_skb_field`.
- Local types: none declared in this file.

## Control Flow

At runtime the loader attaches the program sections (`tp_btf/task_newtask`, `tp_btf/tcp_probe`). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value. The main helper path includes `bpf_cpumask_test_cpu`, `bpf_sk_storage_get`.

## Dependencies

- Includes: `vmlinux.h`, `bpf/bpf_tracing.h`, `bpf/bpf_helpers.h`, `bpf_misc.h`, `nested_trust_common.h`.
- BPF helpers/kfunc-style calls: `bpf_cpumask_test_cpu`, `bpf_sk_storage_get`.
- The program depends on libbpf map-definition syntax, BTF typing, and kernel support for the listed map kinds.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`tp_btf/task_newtask`, `tp_btf/tcp_probe`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- Several paths are intentionally negative verifier cases; making them load successfully, or changing the expected diagnostic, can hide verifier regressions.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Verifier signal: expected-failure programs should fail with the annotated message or expected rejection path, while success companions continue to load.
- Map signal: userspace-visible maps should contain the expected counters, records, or scratch state after the test scenario, with no stale entries that break repeat runs.
