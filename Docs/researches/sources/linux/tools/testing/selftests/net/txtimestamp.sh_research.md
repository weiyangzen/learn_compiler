# Research: sources/linux/tools/testing/selftests/net/txtimestamp.sh

## Purpose
`txtimestamp.sh` is the shell harness for `txtimestamp`. It creates deterministic loopback and ingress delay with netem/ifb so the C program can validate transmit SND and ACK timestamp timing.

## Important APIs/Data Structures
The main helpers are `setup`, `run_test_v4v6`, `run_test_tcpudpraw`, `run_test_all`, `run_test_one`, and `main`. It uses `tc qdisc`, `tc filter`, `mirred` redirect, `modprobe ifb`, `ip link`, and `in_netns.sh`.

## Control Flow
With no arguments, the script enters a network namespace if needed, calls `setup`, then runs all protocol families and option combinations. `run_test_v4v6` invokes `./txtimestamp` for IPv4 localhost and IPv6 localhost with expected SND delay of 10 ms and ACK delay of 60 ms. `run_test_tcpudpraw` covers TCP, UDP, UDP with fixed timestamp key, raw UDP, raw IP, and PF_PACKET. `run_test_all` repeats those cases with setsockopt timestamp requests, cmsg timestamp requests, and timestamp-without-data mode. `-r|--run` configures the environment and runs one supplied `txtimestamp` command.

## Dependencies
Requires root/network namespace privileges, `tc`, `ifb` module support, loopback, qdisc `netem`, ingress qdisc, `mirred`, `in_netns.sh`, and a built `txtimestamp` binary.

## Integration Points
This script is the selftests/net automation wrapper around `txtimestamp.c`. It relies on `./in_netns.sh` to isolate loopback qdisc changes from the host environment.

## Risks
The harness uses `set -e`, so any setup failure aborts the run. Timing expectations can be too strict on slow or noisy systems. The script names the IFB device `ifb_netem0`, which can conflict if the namespace is not isolated. Cleanup is left to namespace teardown rather than explicit qdisc removal.

## Test/Build Signals
A full successful run prints `OK. All tests passed`. Failures propagate from `txtimestamp`, `tc`, `ip`, or module setup. No build step is present in the script, but `txtimestamp` must already be compiled.
