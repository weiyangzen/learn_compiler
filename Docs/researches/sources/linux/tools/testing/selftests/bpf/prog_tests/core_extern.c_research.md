# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/core_extern.c

## Purpose
Tests CO-RE extern resolution for kernel config values, kernel version externs, and custom config-file inputs.

## Important APIs/data structures
Uses `test_core_extern` skeleton, `uname`, `KERNEL_VERSION`, `mmap`-related setup, and a table of `struct test_case` entries containing config text, expected failure, and expected skeleton data.

## Control flow
The test iterates cases, optionally writes temporary config content, opens/loads the skeleton with custom options, and compares populated `.data` fields with expected extern values. Some cases intentionally fail when config values are invalid or missing.

## Dependencies
Requires generated skeleton, kernel version parsing, access to kernel config semantics, and libbpf extern handling.

## Integration points
Connects libbpf’s extern resolution machinery with BPF program data sections.

## Risks
Kernel release strings that do not parse as major.minor.patch reduce version assertions.

## Test/build signals
Success is expected load outcome per case and matching resolved extern values for booleans, tristates, integers, chars, and version.
