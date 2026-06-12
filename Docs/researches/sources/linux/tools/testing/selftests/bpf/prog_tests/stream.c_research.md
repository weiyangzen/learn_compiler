# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/stream.c

## Purpose
This file tests BPF program stream output support, including success/failure skeleton suites, syscall-level stream reads, and fault-address reporting from arena read/write faults.

## Important APIs/data structures
It uses `stream` and `stream_fail` skeletons, `RUN_TESTS`, `bpf_prog_test_run_opts`, `bpf_prog_stream_read`, `BPF_STREAM_STDOUT`, `BPF_STREAM_STDERR`, and `bpf_prog_stream_read_opts`. `test_address()` compares streamed stderr text against a BSS fault address.

## Control flow
`test_stream_failure()` and `test_stream_success()` delegate to generated skeleton test suites. `test_stream_syscall()` runs a stream-producing program, validates error cases for bad program FD, bad stream ID, and bad buffer, then reads stdout in small chunks. `test_stream_arena_fault_address()` skips unsupported architectures, loads the skeleton, and runs read-fault and write-fault subtests that assert stderr contains the expected fault address.

## Dependencies
Dependencies include stream helper kernel support, generated skeletons, `sys/mman.h`, and architecture support for arena fault reporting on x86_64 or aarch64.

## Integration points
The file integrates BPF test-run execution with the user-space stream-read syscall wrapper. Arena fault tests integrate BSS-reported fault addresses with textual stream output.

## Risks
Fault-address output format must remain stable enough for substring matching. The tests rely on stream buffering behavior and exact error codes. Arena fault reporting is architecture-limited.

## Test/build signals
Passing signals are successful generated success tests, expected generated failure tests, correct `-EINVAL`, `-ENOENT`, and `-EFAULT` error cases, stdout byte counts of 2 then 1 then 0, and stderr containing the reported fault address.
