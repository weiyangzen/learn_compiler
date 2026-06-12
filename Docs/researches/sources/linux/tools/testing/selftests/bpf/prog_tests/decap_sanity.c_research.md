# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/decap_sanity.c

## Purpose
Runs a sanity test for packet decapsulation BPF behavior.

## Important APIs/data structures
Uses the generated decapsulation skeleton, packet test-run options, and network helper-provided packet fixtures or interface setup.

## Control flow
The test loads the BPF decapsulation program, constructs or references an encapsulated packet input, runs it with `bpf_prog_test_run_opts`, and checks return code and output packet shape.

## Dependencies
Requires generated skeleton, packet test-run support, and kernel helpers used by the BPF program.

## Integration points
Provides a focused userspace harness for validating BPF packet header manipulation.

## Risks
Packet layout assumptions must match the BPF program parser and kernel helper semantics.

## Test/build signals
Success is clean load plus expected decapsulation return value and output size/content.
