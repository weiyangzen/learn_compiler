# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/core_read_macros.c

## Purpose
Validates BPF CO-RE read macros by loading and running generated macro-access tests.

## Important APIs/data structures
Uses `test_core_read_macros` skeleton and selftest assertions against BSS/output fields populated by BPF programs.

## Control flow
The test opens and loads the skeleton, attaches or runs the relevant programs, triggers execution, then compares BPF-recorded values to expected constants before destroying the skeleton.

## Dependencies
Requires generated skeleton, vmlinux BTF, CO-RE relocation support, and kernel fields referenced by the BPF program.

## Integration points
Connects macro-level BPF source helpers with libbpf CO-RE relocation and userspace assertions.

## Risks
If kernel BTF changes field availability, macro tests can fail even when userspace code is unchanged.

## Test/build signals
Success is clean skeleton lifecycle and exact expected values from the BPF-side macro reads.
