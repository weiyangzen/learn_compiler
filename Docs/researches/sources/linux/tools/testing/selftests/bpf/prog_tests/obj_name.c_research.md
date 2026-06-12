# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/obj_name.c

## Purpose
Validates kernel object name rules for BPF programs and maps, including empty names, maximum valid length, too-long names, and names containing a newline.

## Important APIs/data structures
Uses raw `BPF_PROG_LOAD` and `BPF_MAP_CREATE` syscalls through `union bpf_attr`. Program instructions are a minimal two-instruction sched_cls program.

## Control flow
For each test name, the file copies the name into `attr.prog_name`, attempts program load, and checks success or `EINVAL`. It then repeats the same pattern for `attr.map_name` when creating an array map. Any successful fd is closed.

## Dependencies
Requires raw BPF syscall access and kernel object-name validation.

## Integration points
Covers kernel API validation independent of libbpf skeletons.

## Risks
The test encodes `BPF_OBJ_NAME_LEN` behavior implicitly through string lengths. Kernel policy changes around allowed characters or max length affect expected outcomes.

## Test/build signals
A pass requires empty and 15-character names to succeed, 16-character and newline-containing names to fail with `EINVAL`, for both program and map creation.
