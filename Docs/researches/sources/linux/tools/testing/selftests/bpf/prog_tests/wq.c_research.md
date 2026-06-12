# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/wq.c

## Purpose
Tests BPF workqueue success/failure cases and verifies that maps lacking BTF are rejected when used with `bpf_wq`.

## Important APIs/Data Structures
Uses `wq` and `wq_failures` skeletons, `RUN_TESTS`, `bpf_prog_test_run_opts`, `bpf_map_create`, `bpf_map__reuse_fd`, `bpf_program__insns`, `bpf_program__insn_cnt`, and raw `bpf_prog_load` with verifier logs.

## Control Flow
`serial_test_wq()` runs generated success tests, reloads `wq`, attaches it, test-runs a sleepable syscall-array program, waits briefly, and checks `ok_sleepable`. `serial_test_failures_wq()` runs generated failure tests. `test_wq_custom()` runs `test_failure_map_no_btf()`, which swaps in an array map without BTF and expects verifier rejection with a specific log message.

## Dependencies
Depends on `test_progs.h`, `wq.skel.h`, `wq_failures.skel.h`, workqueue-capable kernel support, and BTF-aware map loading.

## Integration Points
Integrates generated skeleton tests with manual verifier-log validation for a lower-level map replacement scenario.

## Risks
The custom negative test depends on exact verifier wording. Timing for the workqueue callback is handled by `usleep(50)` and could be sensitive on slow systems.

## Test/Build Signals
Passing signals include generated test success, a zero `bpf_prog_test_run_opts` retval, `ok_sleepable == (1 << 1)`, and a verifier log containing the map-BTF requirement text.
