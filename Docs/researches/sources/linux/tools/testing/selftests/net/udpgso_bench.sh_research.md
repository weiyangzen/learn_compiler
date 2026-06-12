# Research: sources/linux/tools/testing/selftests/net/udpgso_bench.sh

## Purpose
`udpgso_bench.sh` orchestrates benchmark and audit runs for `udpgso_bench_tx` and `udpgso_bench_rx`. It covers TCP, UDP, UDP sendmmsg, UDP GSO, zerocopy, transmit timestamping, and audit combinations for IPv4 and IPv6.

## Important APIs/Data Structures
The script defines kselftest status constants and counters (`num_pass`, `num_err`, `num_skip`), a fixed `TESTPORT=8000`, and helpers `kselftest_test_exitcode`, `kselftest_exit`, `wake_children`, `run_one`, `run_in_netns`, `run_udp`, `run_tcp`, and `run_all`.

## Control Flow
Default execution builds IPv4 and IPv6 argument sets and runs TCP and UDP groups. `run_in_netns` executes a subprocess inside `in_netns.sh` and records the result. `run_one` starts UDP and TCP receivers on the test port, waits until both sockets are listening via `ss`, then runs the transmitter with provided arguments. Exit handling converts child results into kselftest pass/skip/fail status.

## Dependencies
Requires Bash, `in_netns.sh`, `ss`, built `udpgso_bench_rx` and `udpgso_bench_tx`, root/network namespace support, and signalable background jobs.

## Integration Points
This is the high-level benchmark runner for the UDP GSO benchmark C programs. It follows kselftest exit code conventions and wraps skip propagation from features such as zerocopy.

## Risks
The listener readiness check expects exactly two sockets on `TESTPORT`; stale listeners inside the namespace or delayed startup can fail the run. Background jobs are signaled with `SIGHUP` on exit. Some TCP zerocopy audit coverage is commented out due to intermittent failures.

## Test/Build Signals
Final output is `udpgso_bench.sh: PASS=... SKIP=... FAIL=...` followed by a PASS/SKIP/FAIL line. Missing binaries or listener timeout exits nonzero.
