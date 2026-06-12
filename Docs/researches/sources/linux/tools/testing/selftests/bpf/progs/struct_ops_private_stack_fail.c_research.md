# Research: sources/linux/tools/testing/selftests/bpf/progs/struct_ops_private_stack_fail.c

## Purpose

This is a negative verifier fixture for BPF `struct_ops`; it intentionally registers a malformed or unsupported callback pattern so the selftest can assert the expected load-time rejection.

## Important APIs/Data Structures

- Functions/program labels: `subprog2`, `subprog1`, `BPF_PROG`.
- BPF helpers/kfunc calls: `bpf_testmod_ops3_call_test_2`.
- Important structs/types referenced or declared include `bpf_testmod_ops3`.

## Control Flow

- The loader instantiates the `.struct_ops` or `.struct_ops.link` object and binds its function-pointer fields to BPF programs declared in `struct_ops/...` sections.
- Nested subprogram calls allocate local stack frames and call test-module struct_ops helpers, stressing private-stack accounting and recursion checks.

## Dependencies

- Direct includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`, `../test_kmods/bpf_testmod.h`.
- Runtime helper/kfunc dependencies: `bpf_testmod_ops3_call_test_2`.
- Depends on BTF type information for the operation structure and on kernel/libbpf struct_ops loading support.

## Integration Points

- Libbpf discovers this file through its section names: `license`, `struct_ops`, `.struct_ops`.
- Integrates with `bpf_testmod` or `tcp_congestion_ops`-style kernel callbacks through `.struct_ops` objects and, for `.link`, explicit struct_ops links.

## Risks

- This file may be intentionally unloadable or optional; treating a verifier rejection as a regression without checking the expected selftest outcome would be wrong.
- Callback prototypes must exactly match the kernel BTF operation type; small signature or field-order changes cause load-time rejection.
- Referenced kptr, timer, private-stack, and tail-call interactions are verifier-sensitive and can change behavior when helper contracts evolve.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Negative/optional-load signal: the harness is expected to assert a specific verifier message, attach failure, or optional program handling rather than simple success.
- Runtime/load signal: struct_ops registration, link creation, callback invocation, or intended verifier rejection is the primary pass/fail condition.
