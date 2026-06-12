# Research: sources/linux/tools/testing/selftests/bpf/test_kmods/bpf_testmod.h

## Purpose
This header defines the shared structs used by `bpf_testmod` tracepoints, kfunc iterators, and struct_ops providers. It is the module's public ABI for BPF-side and kernel-side selftest code.

## Important APIs/Data Structures
It defines read/write/writable trace contexts, `struct bpf_iter_testmod_seq`, three struct_ops families (`bpf_testmod_ops`, `bpf_testmod_ops2`, `bpf_testmod_ops3`), `struct st_ops_args`, `struct bpf_testmod_st_ops`, and `struct bpf_testmod_multi_st_ops`. The primary `bpf_testmod_ops` includes callback slots, nullable/refcounted task arguments, return-ref kptr testing, data fields, and a contiguous `tramp_1` through `tramp_40` region.

## Control Flow
There is no control flow. The header fixes callback signatures and data layout consumed by module registration and BPF struct_ops maps.

## Dependencies
It includes `<linux/types.h>` and forward-declares `struct task_struct` and `struct cgroup`. It is included by the module, tracepoint header, and BPF/user build artifacts that need matching layouts.

## Integration Points
The structs are consumed by `bpf_testmod.c` registration callbacks, generated BTF, BPF programs using struct_ops, and tracepoint contexts. The trampoline field sequence is checked at module init.

## Risks
Field layout changes are high impact because BTF, verifier expectations, and generated skeletons depend on them. Callback signature changes can invalidate BPF programs or struct_ops registration.

## Test/Build Signals
Build failures surface type mismatch quickly. Runtime struct_ops attach tests validate that callbacks, data fields, and context structs match verifier expectations.
