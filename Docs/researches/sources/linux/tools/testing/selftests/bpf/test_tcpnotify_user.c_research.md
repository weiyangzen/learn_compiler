# Research: sources/linux/tools/testing/selftests/bpf/test_tcpnotify_user.c

## Purpose
`test_tcpnotify_user.c` is the user-space harness for the TCP notify BPF selftest. It attaches a SOCK_OPS program to a cgroup, listens for perf-event notifications, injects a blocked TCP connection attempt, and verifies BPF counters match received notifications.

## Important APIs/data structures
Global `pthread_t tid`, `exit_thread`, and `rx_callbacks` coordinate perf-buffer polling. `dummyfn()` validates each `struct tcp_notifier` event against magic bytes `de ad be ef` and increments `rx_callbacks`. `tcp_notifier_poller()` loops on `perf_buffer__poll()`. `verify_result()` compares `struct tcpnotify_globals.ncalls` with callback count. `main()` owns BPF object loading, cgroup attach, perf buffer creation, shell command execution, map lookup, and cleanup.

## Control flow
`main()` creates and joins cgroup `/foo`, loads `test_tcpnotify_kern.bpf.o` as `BPF_PROG_TYPE_SOCK_OPS`, attaches it to `BPF_CGROUP_SOCK_OPS`, finds `perf_event_map` and `global_map`, starts a polling thread, adds an iptables DROP rule for `TESTPORT`, runs `nc 127.0.0.1 TESTPORT`, deletes the DROP rule, reads globals from `global_map`, waits, stops and joins the polling thread, verifies counts, prints `PASSED!`, and detaches/cleans up.

## Dependencies
The file depends on pthreads, libbpf, cgroup helpers, `testing_helpers.h`, `test_tcpnotify.h`, iptables, netcat, perf-event maps, and root/network privileges.

## Integration points
It integrates with `test_tcpnotify_kern.bpf.o` map names and perf payload format. It also manipulates host firewall state through shell commands, so it sits at the boundary between BPF sock_ops tests and system networking tools.

## Risks
`system()` calls mutate iptables and can leave rules behind if interrupted before deletion. `sleep(10)` makes timing coarse and environment-sensitive. If `global_map` lookup succeeds before all perf events have been delivered, callback verification can be flaky. Cleanup calls `bpf_prog_detach()` even if `cg_fd` is invalid. Netcat availability and behavior are external dependencies.

## Test/build signals
Success prints `PASSED!` and exits 0. Failure messages identify load, attach, map lookup, command execution, thread join, or stats mismatch. Build requires the matching BPF object and shared helper libraries.
