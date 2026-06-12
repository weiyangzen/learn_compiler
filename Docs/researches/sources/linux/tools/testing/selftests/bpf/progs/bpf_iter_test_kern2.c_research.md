# Research: sources/linux/tools/testing/selftests/bpf/progs/bpf_iter_test_kern2.c

## Purpose
Implements BPF iterator selftest logic for sections `iterator`. It walks kernel or BPF objects exposed through iterator contexts and records counters or sequence output consumed by the selftest harness.

## Important APIs/Data Structures
Sections: none declared in this file. Maps/data: no BPF map definition in this file. Functions/callbacks: none declared in this file; BPF_PROG-style wrappers: 0. Globals and knobs: none declared in this file. Kernel/user visible structs or local type references: none declared in this file. Helper/kfunc calls observed: none declared in this file.

## Control Flow
The iterator callback receives a typed iterator context, exits early when the current element is null, then reads the exposed object and updates global counters or writes a seq-file record. Sleepable variants use `iter.s/...` sections to validate the sleepable attach mode.

## Dependencies
Includes: `bpf_iter_test_kern_common.h`. Defined macros: `START_CHAR`. Test-loader annotations: none declared in this file. Build depends on standard libbpf helper headers and kernel UAPI types.

## Integration Points
Loaded by iterator selftests through libbpf skeletons, then attached to a pin, link, or iterator fd. Results are observed from seq output, global variables, or map contents.

## Risks
context field accesses depend on BTF names and attach-type specific verifier constraints

## Test/Build Signals
iterator run should produce expected seq output or global counter changes without verifier rejection.
