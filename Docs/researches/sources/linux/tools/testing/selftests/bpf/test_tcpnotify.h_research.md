# Research: sources/linux/tools/testing/selftests/bpf/test_tcpnotify.h

## Purpose
`test_tcpnotify.h` defines shared structures and constants for the TCP notify sock_ops/perf-event selftest. It is the ABI between `test_tcpnotify_user.c` and the matching BPF object.

## Important APIs/data structures
`struct tcpnotify_globals` stores `total_retrans` and `ncalls`. `struct tcp_notifier` defines the four-byte perf-event payload with `type`, `subtype`, `source`, and `hash`. `TESTPORT` is the TCP destination port used by the test's iptables and netcat commands.

## Control flow
The header has no executable code. The BPF program emits `tcp_notifier` events and updates `tcpnotify_globals`; user-space consumes both.

## Dependencies
It relies on `__u32` and `__u8` being defined before inclusion.

## Integration points
`test_tcpnotify_user.c` includes this header for perf-buffer payload validation, global-map lookup, and iptables port selection. The BPF object must use the exact same layouts.

## Risks
The include guard uses `_TEST_TCPBPF_H`, the same name as `test_tcpbpf.h`, which can suppress one header if both are included in a single translation unit. The magic perf payload bytes are hardcoded by convention, not self-describing.

## Test/build signals
Build success confirms shared types are visible. Runtime success requires `ncalls > 0` and the number of valid perf callbacks to equal `ncalls`.
