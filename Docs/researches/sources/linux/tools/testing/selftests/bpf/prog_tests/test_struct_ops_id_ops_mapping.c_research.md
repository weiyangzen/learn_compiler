# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/test_struct_ops_id_ops_mapping.c

## Purpose
This selftest verifies that struct_ops map IDs can be passed into BPF programs and resolved back to the correct operations mapping across two separate skeletons.

## Important APIs/data structures
It uses `struct_ops_id_ops_mapping1` and `struct_ops_id_ops_mapping2` skeletons. Host-side code reads `struct bpf_map_info.id` with `bpf_map_get_info_by_fd()` and stores those IDs into each skeleton's BSS `st_ops_id`.

## Control flow
The subtest opens and loads both skeletons, fetches each struct_ops map ID, writes it to BSS, attaches both skeletons, triggers tracing execution with `sys_gettid()`, then directly test-runs each skeleton's `syscall_prog`. It finally asserts both skeletons' `test_err` fields are zero.

## Dependencies
Dependencies include struct_ops support, map-info syscalls, two generated skeletons, and BPF programs that can consume map IDs.

## Integration points
The test crosses userspace map metadata, BSS configuration, attached struct_ops maps, tracing-triggered calls, and prog-test-run calls.

## Risks
The test assumes map IDs remain stable after load and before program execution. Either skeleton failing to attach prevents validation of the cross-object mapping behavior.

## Test/build signals
Pass requires both skeletons to load/attach, map-info calls to succeed, program test-runs to succeed, and both `test_err` values to remain zero.
