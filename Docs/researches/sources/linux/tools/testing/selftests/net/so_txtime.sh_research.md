# Research: sources/linux/tools/testing/selftests/net/so_txtime.sh

## Purpose
`so_txtime.sh` builds a two-namespace veth topology and runs regression cases for the `SO_TXTIME` API over IPv4 and IPv6 with `fq` and, when available, `etf` qdiscs.

## Important APIs and Data Structures
The script defines namespaces `NS1` and `NS2`, veth device `veth0`, fixed IPv4 addresses `192.168.1.1/2`, fixed IPv6 addresses `fd::1/2`, and binary `./so_txtime`. Helpers `run_test`, `do_test`, and `do_fail_test` coordinate paired sender/receiver executions.

## Control Flow
The script creates two namespaces, connects them with a veth pair, assigns fixed MAC and IP addresses, and adds `fq` on the sender side. `run_test` starts a receiver in `NS2` and a sender in `NS1` with a shared nanosecond start time. It runs expected-success cases under `fq`, then tries to replace the root qdisc with `etf clockid CLOCK_TAI delta 400000`. If `etf` is available it runs both expected-failure and expected-success cases; otherwise it skips when no prior failures occurred.

## Dependencies
It depends on root privileges, `ip`, `tc`, `date`, bash, namespace/veth support, qdisc `fq`, optional qdisc `etf`, and the compiled `so_txtime` binary.

## Integration Points
The wrapper supplies network topology, qdisc configuration, and paired process orchestration for `so_txtime.c`. It converts some cases into expected failures to validate invalid or missed TXTIME handling.

## Risks
The script uses `set -e` during setup but disables it during tests to aggregate results. Timing is inherently environment-sensitive; `KSFT_MACHINE_SLOW` can convert non-skip failures to success at the end. Cleanup unconditionally deletes namespaces and may print errors if setup was interrupted.

## Test/Build Signals
A clean run prints `OK. All tests passed` and exits `0`. Missing `etf` support prints a skip message and may exit kselftest skip code `4`. Failures set `ret=1` unless ignored due to `KSFT_MACHINE_SLOW`.
