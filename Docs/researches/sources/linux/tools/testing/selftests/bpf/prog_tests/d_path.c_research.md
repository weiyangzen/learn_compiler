# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/d_path.c

## Purpose
Tests `bpf_d_path` behavior for file descriptors spanning pipes, sockets, procfs, dev files, deleted files, and memory/type safety checks.

## Important APIs/data structures
Uses `test_d_path`, `test_d_path_check_rdonly_mem`, and `test_d_path_check_types` skeletons. Local `src` stores expected path strings for up to seven files. Helpers call `readlink`, `fstat`, and `close_range`.

## Control flow
The trigger function opens representative FDs, records `/proc/<pid>/fd/<fd>` paths, removes a temp file to produce a deleted path, and issues fstat/close events. Subtests attach/load BPF programs, trigger events, compare captured paths, and run negative memory/type verifier checks.

## Dependencies
Requires procfs, `/dev/urandom`, `/tmp`, close_range syscall number fallback, and generated tracing skeletons.

## Integration points
Connects BPF path helper output with userspace procfs path observations.

## Risks
Path strings vary by filesystem namespace and deleted-file formatting.

## Test/build signals
Success is matching path captures and expected pass/fail results for read-only memory and type-check variants.
