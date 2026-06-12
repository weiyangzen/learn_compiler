# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/file_reader.c

## Purpose
Tests BPF file-reading helpers against initialized file contents, user pointers, mapped memory, and expected failure programs.

## Important APIs/data structures
Uses `file_reader` and `file_reader_fail` skeletons, `dlopen`/`dlsym`-style dynamic loading headers, `mmap`, a global `user_ptr`, and helper `initialize_file_contents`.

## Control flow
The setup function prepares file contents and memory mappings. `run_test` selects a BPF program by name, runs or attaches it, and validates that BPF read results match expected strings or buffers. The main test runs failure skeleton cases and then success program subtests.

## Dependencies
Requires generated skeletons, file/mmap support, dynamic loader availability, and kernel helpers used by BPF-side file reading.

## Integration points
Connects userspace file/memory setup with BPF helper reads and verifier failure coverage.

## Risks
Temporary file contents and mappings must remain valid while BPF programs execute.

## Test/build signals
Success is expected failure-case rejection plus exact content matches for each success reader program.
