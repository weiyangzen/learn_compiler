# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/core_kern.c

## Purpose
Runs the lightweight skeleton test for kernel CO-RE relocation support.

## Important APIs/data structures
Uses `core_kern.lskel.h`, the generated light skeleton open/load/attach helpers, and BSS/data exposed by that skeleton.

## Control flow
The test opens and loads the light skeleton, attaches it, triggers execution through the normal test harness timing, validates expected state, and destroys the skeleton.

## Dependencies
Requires light-skeleton generation, vmlinux BTF availability, and kernel support for the referenced CO-RE accesses.

## Integration points
Provides a minimal host-side entry for a BPF-side kernel CO-RE test.

## Risks
Most behavior is hidden in the generated BPF source and light skeleton, so this file mainly verifies integration.

## Test/build signals
Success is clean light-skeleton open/load/attach and expected BPF-side completion without assertion failure.
