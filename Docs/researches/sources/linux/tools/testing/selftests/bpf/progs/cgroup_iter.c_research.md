# Research: sources/linux/tools/testing/selftests/bpf/progs/cgroup_iter.c

## Purpose
Implements BPF iterator selftest logic for sections `license, iter/cgroup`. It walks kernel or BPF objects exposed through iterator contexts and records counters or sequence output consumed by the selftest harness.

## Important APIs/Data Structures
Sections: `license`, `iter/cgroup`. Maps/data: no BPF map definition in this file. Functions/callbacks: `cgroup_id`, `cgroup_id_printer`; BPF_PROG-style wrappers: 0. Globals and knobs: `_license`, `terminate_early`, `terminal_cgroup`. Kernel/user visible structs or local type references: `cgroup`, `bpf_iter__cgroup`, `seq_file`. Helper/kfunc calls observed: none declared in this file.

## Control Flow
The iterator callback receives a typed iterator context, exits early when the current element is null, then reads the exposed object and updates global counters or writes a seq-file record. Sleepable variants use `iter.s/...` sections to validate the sleepable attach mode.

## Dependencies
Includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`. Defined macros: none declared in this file. Test-loader annotations: none declared in this file. Build depends on kernel BTF/vmlinux type availability.

## Integration Points
Loaded by iterator selftests through libbpf skeletons, then attached to a pin, link, or iterator fd. Results are observed from seq output, global variables, or map contents.

## Risks
context field accesses depend on BTF names and attach-type specific verifier constraints

## Test/Build Signals
successful clang/libbpf build must preserve section names `license`, `iter/cgroup`; iterator run should produce expected seq output or global counter changes without verifier rejection.
