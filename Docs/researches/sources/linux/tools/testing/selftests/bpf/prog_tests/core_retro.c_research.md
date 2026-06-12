# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/core_retro.c

## Purpose
Checks retroactive CO-RE compatibility behavior through the `test_core_retro` skeleton.

## Important APIs/data structures
Uses `test_core_retro` skeleton, libbpf skeleton lifecycle helpers, and test assertions over BPF-side output.

## Control flow
The test opens/loads the skeleton, attaches it, triggers execution with a brief wait or harness event, validates expected relocated values, and destroys the skeleton.

## Dependencies
Requires generated skeleton, BTF availability, and CO-RE support for the referenced compatibility scenario.

## Integration points
Provides a focused test-runner entry point for BPF-side retro CO-RE cases.

## Risks
Userspace code is thin; most failure details are in BPF source or verifier logs.

## Test/build signals
Success is skeleton load/attach plus expected BPF-side state with no assertion failures.
