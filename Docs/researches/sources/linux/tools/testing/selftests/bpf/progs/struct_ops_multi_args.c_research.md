# Research: sources/linux/tools/testing/selftests/bpf/progs/struct_ops_multi_args.c

## Purpose

This is a BPF `struct_ops` selftest program. It registers callbacks against test-module or TCP-style operations and exercises loader, verifier, callback ABI, kfunc, or lifecycle behavior through `.struct_ops`/`.struct_ops.link` objects.

## Important APIs/Data Structures

- Functions/program labels: `__msg`.
- BPF helpers/kfunc calls: `bpf_task_release`, `bpf_tail_call`.
- Map definitions: `prog_array (BPF_MAP_TYPE_PROG_ARRAY)`.
- Important structs/types referenced or declared include `task_struct`, `bpf_testmod_ops`.

## Control Flow

- The loader instantiates the `.struct_ops` or `.struct_ops.link` object and binds its function-pointer fields to BPF programs declared in `struct_ops/...` sections.
- The callback path attempts a tail call through a program-array map, which is important because struct_ops callback context has extra reference and private-stack restrictions.
- Referenced kernel pointers are acquired, returned, or released along each branch so the verifier can prove or reject ownership transfer.

## Dependencies

- Direct includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`, `../test_kmods/bpf_testmod.h`, `bpf_misc.h`.
- Runtime helper/kfunc dependencies: `bpf_task_release`, `bpf_tail_call`.
- Depends on BTF type information for the operation structure and on kernel/libbpf struct_ops loading support.

## Integration Points

- Libbpf discovers this file through its section names: `license`, `.maps`, `struct_ops/test_refcounted_multi`, `.struct_ops.link`.
- User-space tests can configure or inspect map state through `prog_array (BPF_MAP_TYPE_PROG_ARRAY)`.
- Integrates with `bpf_testmod` or `tcp_congestion_ops`-style kernel callbacks through `.struct_ops` objects and, for `.link`, explicit struct_ops links.

## Risks

- Callback prototypes must exactly match the kernel BTF operation type; small signature or field-order changes cause load-time rejection.
- Referenced kptr, timer, private-stack, and tail-call interactions are verifier-sensitive and can change behavior when helper contracts evolve.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Load signal: libbpf should load the object and create maps/programs corresponding to the section metadata without unexpected verifier diagnostics.
- Runtime/load signal: struct_ops registration, link creation, callback invocation, or intended verifier rejection is the primary pass/fail condition.
