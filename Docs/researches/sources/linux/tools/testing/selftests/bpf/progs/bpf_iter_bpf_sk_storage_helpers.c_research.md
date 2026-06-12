# Research: sources/linux/tools/testing/selftests/bpf/progs/bpf_iter_bpf_sk_storage_helpers.c

## Purpose
Implements BPF iterator selftest logic for sections `license, .maps, iter/bpf_sk_storage_map, iter/task_file, iter/tcp`. It walks kernel or BPF objects exposed through iterator contexts and records counters or sequence output consumed by the selftest harness.

## Important APIs/Data Structures
Sections: `license`, `.maps`, `iter/bpf_sk_storage_map`, `iter/task_file`, `iter/tcp`. Maps/data: `sk_stg_map` (BPF_MAP_TYPE_SK_STORAGE, key int, value int). Functions/callbacks: `delete_bpf_sk_storage_map`, `fill_socket_owner`, `negate_socket_local_storage`; BPF_PROG-style wrappers: 0. Globals and knobs: `_license`. Kernel/user visible structs or local type references: `bpf_iter__bpf_sk_storage_map`, `bpf_iter__task_file`, `task_struct`, `file`, `socket`, `bpf_iter__tcp`, `sock_common`. Helper/kfunc calls observed: `bpf_sk_storage_delete`, `bpf_sk_storage_get`, `bpf_sock_from_file`.

## Control Flow
The iterator callback receives a typed iterator context, exits early when the current element is null, then reads the exposed object and updates global counters or writes a seq-file record. Sleepable variants use `iter.s/...` sections to validate the sleepable attach mode.

## Dependencies
Includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`. Defined macros: none declared in this file. Test-loader annotations: none declared in this file. Build depends on kernel BTF/vmlinux type availability.

## Integration Points
Loaded by iterator selftests through libbpf skeletons, then attached to a pin, link, or iterator fd. Results are observed from seq output, global variables, or map contents.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive; map value/key shape changes can break skeleton layout or harness expectations; context field accesses depend on BTF names and attach-type specific verifier constraints

## Test/Build Signals
successful clang/libbpf build must preserve section names `license`, `.maps`, `iter/bpf_sk_storage_map`, `iter/task_file`, `iter/tcp`; iterator run should produce expected seq output or global counter changes without verifier rejection.
