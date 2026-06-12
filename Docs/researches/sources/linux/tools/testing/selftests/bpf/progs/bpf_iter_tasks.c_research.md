# Research: sources/linux/tools/testing/selftests/bpf/progs/bpf_iter_tasks.c

## Purpose
Implements BPF iterator selftest logic for sections `license, iter/task, iter.s/task`. It walks kernel or BPF objects exposed through iterator contexts and records counters or sequence output consumed by the selftest harness.

## Important APIs/Data Structures
Sections: `license`, `iter/task`, `iter.s/task`. Maps/data: no BPF map definition in this file. Functions/callbacks: `dump_task`, `dump_task_sleepable`; BPF_PROG-style wrappers: 0. Globals and knobs: `_license`, `num_unknown_tid`, `num_known_tid`, `num_expected_failure_copy_from_user_task`, `num_expected_failure_copy_from_user_task_str`, `num_success_copy_from_user_task`, `num_success_copy_from_user_task_str`. Kernel/user visible structs or local type references: `bpf_iter__task`, `seq_file`, `task_struct`, `pt_regs`. Helper/kfunc calls observed: `bpf_copy_from_user_task`, `bpf_copy_from_user_task_str`, `bpf_strncmp`, `bpf_task_pt_regs`.

## Control Flow
The iterator callback receives a typed iterator context, exits early when the current element is null, then reads the exposed object and updates global counters or writes a seq-file record. Sleepable variants use `iter.s/...` sections to validate the sleepable attach mode.

## Dependencies
Includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`. Defined macros: none declared in this file. Test-loader annotations: none declared in this file. Build depends on kernel BTF/vmlinux type availability.

## Integration Points
Loaded by iterator selftests through libbpf skeletons, then attached to a pin, link, or iterator fd. Results are observed from seq output, global variables, or map contents.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive; context field accesses depend on BTF names and attach-type specific verifier constraints

## Test/Build Signals
successful clang/libbpf build must preserve section names `license`, `iter/task`, `iter.s/task`; iterator run should produce expected seq output or global counter changes without verifier rejection.
