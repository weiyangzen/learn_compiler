# Research: sources/linux/tools/testing/selftests/bpf/progs/tracing_struct.c

## Purpose
This program validates BPF tracing argument decoding for structs and unions passed to kernel test module functions. It covers fentry and fexit handling, return values, and direct argument access through BTF.

## Important APIs and Data Structures
Globals named `t*` and `ut*` store observed scalar fields and returns. Entry points use `BPF_PROG2` with `struct bpf_testmod_struct_arg_*` and `union bpf_testmod_union_arg_*` arguments. The helpers `bpf_get_func_arg` and `bpf_get_func_arg_cnt` are used to inspect raw register-level arguments.

## Control Flow
Each fentry program copies struct or union fields into globals before the target function executes. Each fexit program records the same argument fields plus the return value. One test records raw argument count and register values to verify ABI lowering.

## Dependencies
The source depends on `vmlinux.h` for test module BTF types and on tracing helper macros from libbpf headers. The kernel test module must expose the named functions and types.

## Integration Points
Userspace invokes bpf_testmod functions and compares stored globals with expected field values. The file integrates tightly with the BPF test module ABI.

## Risks
Architecture calling conventions and struct-passing rules are central to this test. BTF type or function signature changes require synchronized updates.

## Test/Build Signals
Successful attach to all listed fentry/fexit targets and exact global values after invocation are the main signals.
