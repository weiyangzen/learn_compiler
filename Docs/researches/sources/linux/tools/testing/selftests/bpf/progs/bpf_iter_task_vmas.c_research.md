# Research: sources/linux/tools/testing/selftests/bpf/progs/bpf_iter_task_vmas.c

## Purpose
Implements BPF iterator selftest logic for sections `license, iter/task_vma`. It walks kernel or BPF objects exposed through iterator contexts and records counters or sequence output consumed by the selftest harness.

## Important APIs/Data Structures
Sections: `license`, `iter/task_vma`. Maps/data: no BPF map definition in this file. Functions/callbacks: `proc_maps`; BPF_PROG-style wrappers: 0. Globals and knobs: `_license`, `d_path_buf`, `pid`, `one_task`, `one_task_error`. Kernel/user visible structs or local type references: `bpf_iter__task_vma`, `vm_area_struct`, `seq_file`, `task_struct`, `file`. Helper/kfunc calls observed: `bpf_d_path`.

## Control Flow
The iterator callback receives a typed iterator context, exits early when the current element is null, then reads the exposed object and updates global counters or writes a seq-file record. Sleepable variants use `iter.s/...` sections to validate the sleepable attach mode.

## Dependencies
Includes: `vmlinux.h`, `bpf/bpf_helpers.h`. Defined macros: `VM_READ`, `VM_WRITE`, `VM_EXEC`, `VM_MAYSHARE`, `MINORBITS`, `MINORMASK`, `MAJOR`, `MINOR`, `D_PATH_BUF_SIZE`. Test-loader annotations: none declared in this file. Build depends on kernel BTF/vmlinux type availability.

## Integration Points
Loaded by iterator selftests through libbpf skeletons, then attached to a pin, link, or iterator fd. Results are observed from seq output, global variables, or map contents.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive; context field accesses depend on BTF names and attach-type specific verifier constraints

## Test/Build Signals
successful clang/libbpf build must preserve section names `license`, `iter/task_vma`; iterator run should produce expected seq output or global counter changes without verifier rejection.
