# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/prog_run_opts.c

## Purpose
This test validates `bpf_prog_test_run_opts()` behavior around output buffer sizing, `ENOSPC`, repeat counts, and `bpf_prog_info.run_cnt` accounting.

## Important APIs/data structures
- `check_run_cnt()` reads `struct bpf_prog_info` via `bpf_prog_get_info_by_fd()` and checks `run_cnt`.
- `test_prog_run_opts()` loads `test_pkt_access` skeleton and runs the `test_pkt_access` program with packet fixtures.
- Uses `bpf_enable_stats(BPF_STATS_RUN_TIME)` so run counters are available.

## Control flow
The test enables runtime stats, loads the skeleton, and runs the program with a deliberately too-small five-byte output buffer. It expects syscall error with `errno == ENOSPC`, zero BPF retval, `data_size_out` updated to the full packet size, and no write past the provided buffer. It then runs with no output buffer and repeat count two, expecting success. After each phase it checks `run_cnt` increased by the repeat count.

## Dependencies
Requires BPF runtime stats support, generated `test_pkt_access` skeleton, packet fixtures, and test-run support for the program type.

## Integration points
This harness targets syscall/libbpf option semantics rather than packet logic. It uses the same BPF program as packet-access tests but observes API metadata and program info.

## Risks
`run_cnt` accounting depends on stats being enabled successfully. Tests running concurrently against the same program fd are not expected and would perturb counters.

## Test/build signals
Pass requires stats fd creation, skeleton load, expected `ENOSPC` behavior and output-size reporting, no buffer overflow sentinel change, successful no-output run, and exact run-count increments.
