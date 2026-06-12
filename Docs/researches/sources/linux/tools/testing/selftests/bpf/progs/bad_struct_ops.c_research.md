# Research: sources/linux/tools/testing/selftests/bpf/progs/bad_struct_ops.c

## Purpose
Provides intentionally problematic struct_ops definitions for verifier/libbpf negative testing.

## Important APIs/Data Structures
Uses `bpf_testmod_ops` and `bpf_testmod_ops2` from `bpf_testmod.h`, two struct_ops programs `test_1` and `test_2`, and two `.struct_ops.link` maps `testmod_1` and `testmod_2`.

## Control Flow
The file only defines programs and struct_ops maps. Load-time validation determines whether the object is accepted or rejected by the struct_ops framework.

## Dependencies
Depends on `vmlinux.h`, BPF helper/tracing headers, and `../test_kmods/bpf_testmod.h` from the BPF test module.

## Integration Points
Integrates struct_ops selftests with the BPF test module's operation structs and libbpf struct_ops map handling.

## Risks
Requires the test module definitions to match. Since it is a bad-case object, expected behavior is controlled by the consuming verifier test metadata.

## Test/Build Signals
Success for the surrounding suite is the expected load/validation outcome for the two struct_ops maps and their function assignments.
