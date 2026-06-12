# Research: sources/linux/tools/testing/selftests/bpf/progs/struct_ops_assoc.c

## Purpose

This is a BPF `struct_ops` selftest program. It registers callbacks against test-module or TCP-style operations and exercises loader, verifier, callback ABI, kfunc, or lifecycle behavior through `.struct_ops`/`.struct_ops.link` objects.

## Important APIs/Data Structures

- Functions/program labels: `BPF_PROG`, `syscall_prog_a`, `syscall_prog_b`.
- BPF helpers/kfunc calls: `bpf_get_current_task_btf`, `bpf_kfunc_multi_st_ops_test_1_assoc`.
- Important structs/types referenced or declared include `st_ops_args`, `pt_regs`, `task_struct`, `bpf_testmod_multi_st_ops`.
- Compile-time configuration/macros visible in the file include `MAP_A_MAGIC=1234`, `MAP_B_MAGIC=5678`.

## Control Flow

- The loader instantiates the `.struct_ops` or `.struct_ops.link` object and binds its function-pointer fields to BPF programs declared in `struct_ops/...` sections.

## Dependencies

- Direct includes: `vmlinux.h`, `bpf/bpf_tracing.h`, `bpf_misc.h`, `../test_kmods/bpf_testmod.h`, `../test_kmods/bpf_testmod_kfunc.h`.
- Runtime helper/kfunc dependencies: `bpf_get_current_task_btf`, `bpf_kfunc_multi_st_ops_test_1_assoc`.
- Depends on BTF type information for the operation structure and on kernel/libbpf struct_ops loading support.

## Integration Points

- Libbpf discovers this file through its section names: `license`, `struct_ops`, `tp_btf/sys_enter`, `syscall`, `.struct_ops.link`.
- Integrates with `bpf_testmod` or `tcp_congestion_ops`-style kernel callbacks through `.struct_ops` objects and, for `.link`, explicit struct_ops links.

## Risks

- Callback prototypes must exactly match the kernel BTF operation type; small signature or field-order changes cause load-time rejection.
- Referenced kptr, timer, private-stack, and tail-call interactions are verifier-sensitive and can change behavior when helper contracts evolve.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Load signal: libbpf should load the object and create maps/programs corresponding to the section metadata without unexpected verifier diagnostics.
- Runtime/load signal: struct_ops registration, link creation, callback invocation, or intended verifier rejection is the primary pass/fail condition.
