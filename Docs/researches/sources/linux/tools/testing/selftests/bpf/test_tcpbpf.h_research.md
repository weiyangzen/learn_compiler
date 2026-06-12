# Research: sources/linux/tools/testing/selftests/bpf/test_tcpbpf.h

## Purpose
`test_tcpbpf.h` defines the shared global statistics layout for TCP BPF sock_ops selftests. It is a small ABI header used by BPF programs and user-space readers.

## Important APIs/data structures
`struct tcpbpf_globals` contains counters and observed values: event map index, retransmission count, inbound/outbound data segments, callback test return values, received and acknowledged bytes, listen/close event counts, SYN save state, and client/server window clamp values.

## Control flow
The header has no executable control flow. BPF code writes a `tcpbpf_globals` instance into a map, and user-space tests read it back for assertions.

## Dependencies
It relies on Linux fixed-width aliases such as `__u32` and `__u64` being available from the including file.

## Integration points
The structure forms a map-value contract between TCP BPF kernel-side programs and their user-space selftest harness. Field order and width must match across both compilation targets.

## Risks
Any field insertion, removal, or type-width change is an ABI break for existing compiled BPF objects. The include guard name collides in style with `test_tcpnotify.h` (`_TEST_TCPBPF_H`), so both headers in one translation unit could conflict.

## Test/build signals
Build success confirms consumers provide integer type definitions. Runtime signal is whether user-space sees expected counter values after TCP sock_ops activity.
