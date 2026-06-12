# Research: sources/linux/samples/bpf/test_lwt_bpf.sh

## Purpose
- Functional shell harness for lightweight tunnel BPF samples, building a veth topology and validating LWT hook behavior with route installs, pings, traces, and optional netperf checks.

## Important APIs/Data Structures
- `lookup_mac()`, `setup_one_veth()`, and `cleanup()` manage the veth-based topology.
- `install_test()` and `remove_prog()` install or remove routes with BPF LWT encap sections.
- `expect_fail()`, `match_trace()`, and `filter_trace()` validate command failures and trace output.
- `test_ctx_*`, `test_data*`, `test_cb*`, `test_drop_all*`, `test_push_ll_and_redirect()`, `test_rewrite()`, and netperf tests are individual scenarios.

## Control Flow
- The script prepares networking, clears routes and tracing state, then runs named tests in sequence.
- Each test installs a route with the relevant LWT BPF section and direction, triggers traffic, and checks success, failure, or trace output.
- Cleanup removes routes and devices and restores state at the end or before the next test.

## Dependencies
- Requires root privileges, `ip`, `ping`, tracefs, BPF LWT route encap support, and the prebuilt `test_lwt_bpf.o` object.
- Optional netperf scenarios require netperf tooling.

## Integration Points
- The script is the user-visible test harness for `test_lwt_bpf.c`.
- It integrates with kernel routing through `ip route ... encap bpf` and with tracing through `trace_pipe`/trace buffers.

## Risks
- Network namespace/interface leftovers or existing routes can interfere with deterministic results.
- Trace matching can be timing-sensitive and may miss output on busy systems.
- Optional netperf tests add external dependency and timing variance.

## Test/Build Signals
- Each test prints a start/result message; failures call the `failure()` helper and abort.
- Passing signal is all selected LWT scenarios completing without unexpected command failure or trace mismatch.
