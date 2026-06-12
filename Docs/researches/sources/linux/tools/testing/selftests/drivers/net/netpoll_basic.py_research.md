# Research: sources/linux/tools/testing/selftests/drivers/net/netpoll_basic.py

## Purpose
This Python kselftest tries to trigger `netpoll_poll_dev()` from the netpoll transmit path by congesting a device, sending netconsole messages, and monitoring the kernel function with bpftrace.

## Important APIs/data structures
Constants include `NETCONSOLE_CONFIGFS_PATH`, local/remote netconsole ports, `ITERATIONS`, `MAX_WRITES`, `MAPS`, and `BPF_THREAD`. Key helpers manage ethtool queue/ring settings, dynamic netconsole target creation/deletion, bpftrace execution, traffic generation, and network configuration.

## Control flow
`main` loads netconsole, verifies configfs, creates a `NetDrvEpEnv`, and runs `test_netpoll`. The test reduces queues and ring sizes when possible, starts traffic, creates a dynamic netconsole target, starts a bpftrace thread watching `kprobe:netpoll_poll_dev`, repeatedly writes to `/dev/kmsg`, recreates the netconsole target between batches, then passes only if bpftrace records a hit.

## Dependencies
It depends on the Python selftest library (`NetDrvEpEnv`, `GenerateTraffic`, `bpftrace`, `ethtool`, kselftest exceptions), `modprobe netconsole`, configfs dynamic netconsole support, `/dev/kmsg`, ethtool queue/ring configuration, and bpftrace/kprobe availability.

## Integration points
The test integrates netconsole configfs, netpoll internals, ethtool device reconfiguration, generated endpoint traffic, and bpftrace observability.

## Risks
The docstring states the scenario is driver and environment dependent. Missing bpftrace hits are treated as expected failure rather than a hard functional failure. Queue or ring reconfiguration may be skipped if unsupported.

## Test/build signals
Kselftest output comes from `ksft_run` and `ksft_exit`. `KsftSkipEx` covers missing dependencies; `KsftXfailEx` signals that `netpoll_poll_dev()` was not observed.
