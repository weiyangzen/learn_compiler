# Research: sources/linux/tools/testing/selftests/bpf/progs/struct_ops_autocreate.c

## Purpose

This is a BPF `struct_ops` selftest program. It registers callbacks against test-module or TCP-style operations and exercises loader, verifier, callback ABI, kfunc, or lifecycle behavior through `.struct_ops`/`.struct_ops.link` objects.

## Important APIs/Data Structures

- Functions/program labels: `BPF_PROG`.
- Important structs/types referenced or declared include `bpf_testmod_ops___v1`, `bpf_testmod_ops___v2`.

## Control Flow

- The loader instantiates the `.struct_ops` or `.struct_ops.link` object and binds its function-pointer fields to BPF programs declared in `struct_ops/...` sections.
- Most execution is loader-facing: the critical behavior is whether libbpf and the kernel accept, autocreate, detach, or reject the declared struct_ops object shape.

## Dependencies

- Direct includes: `linux/bpf.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`.
- Depends on BTF type information for the operation structure and on kernel/libbpf struct_ops loading support.

## Integration Points

- Libbpf discovers this file through its section names: `license`, `struct_ops/test_1`, `.struct_ops.link`, `?.struct_ops`, `?.struct_ops.link`.
- Integrates with `bpf_testmod` or `tcp_congestion_ops`-style kernel callbacks through `.struct_ops` objects and, for `.link`, explicit struct_ops links.

## Risks

- This file may be intentionally unloadable or optional; treating a verifier rejection as a regression without checking the expected selftest outcome would be wrong.
- Callback prototypes must exactly match the kernel BTF operation type; small signature or field-order changes cause load-time rejection.
- Referenced kptr, timer, private-stack, and tail-call interactions are verifier-sensitive and can change behavior when helper contracts evolve.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Negative/optional-load signal: the harness is expected to assert a specific verifier message, attach failure, or optional program handling rather than simple success.
- Runtime/load signal: struct_ops registration, link creation, callback invocation, or intended verifier rejection is the primary pass/fail condition.
