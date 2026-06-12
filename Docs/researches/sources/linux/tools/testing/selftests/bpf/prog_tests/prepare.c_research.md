# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/prepare.c

## Purpose
This test validates `bpf_object__prepare()`, ensuring map file descriptors are created during preparation before load and that a prepared object can still load and run correctly.

## Important APIs/data structures
- `check_prepared()` iterates all maps in an object and returns true only when every map has a nonnegative fd.
- `test_prepare_no_load()` tests preparation without loading programs.
- `test_prepare_load()` prepares, loads, test-runs `skel->progs.program`, and checks BSS error state.
- Uses `prepare.skel.h`, `pkt_v4`, and `bpf_prog_test_run_opts()`.

## Control flow
Both subtests open the skeleton and first assert maps are not prepared. The no-load subtest calls `bpf_object__prepare()` and asserts all map fds now exist. The load subtest prepares, loads, verifies map fds remain valid, obtains the program fd, runs it with an IPv4 packet, checks zero retval, and confirms `skel->bss->err == 0`.

## Dependencies
Requires libbpf object preparation support, generated `prepare` skeleton, and network packet fixtures.

## Integration points
This is a libbpf lifecycle test that sits between skeleton open and full load. It uses the selftest subtest runner for `prepare_load` and `prepare_no_load`.

## Risks
The helper treats all maps uniformly; future libbpf map types with intentionally delayed fd creation could require adjustment. The load subtest depends on BPF-side program semantics visible only through retval and BSS error.

## Test/build signals
Pass requires `bpf_object__prepare()` success, all map fds nonnegative after preparation, successful load/test-run in the load variant, zero retval, and zero BSS error.
