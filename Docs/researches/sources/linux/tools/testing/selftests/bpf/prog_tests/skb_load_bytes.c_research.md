# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/skb_load_bytes.c

## Purpose
This test verifies `bpf_skb_load_bytes()` behavior through a sched-classifier BPF program. It checks both an invalid offset path and a valid offset path using the selftest IPv4 packet fixture.

## Important APIs/data structures
The harness uses the `skb_load_bytes` skeleton, BSS fields `load_offset` and `test_result`, `struct __sk_buff`, and `bpf_prog_test_run_opts`. The BPF entry point is `skb_process`.

## Control flow
`test_skb_load_bytes()` opens and loads the skeleton, obtains the `skb_process` program FD, and runs it twice. The first run sets `load_offset` to `UINT32_MAX` and expects `test_result == -EFAULT`. The second run sets offset `10` and expects `test_result == 0`.

## Dependencies
Dependencies include the generated `skb_load_bytes.skel.h`, libbpf test-run support, the `pkt_v4` fixture from `network_helpers.h`, and kernel sched-cls test execution.

## Integration points
The file integrates user-controlled BSS parameters with BPF helper execution. It is a focused regression harness for helper bounds checking and valid packet byte access.

## Risks
The test can fail if packet fixture length changes, if helper error codes change, if the skeleton is stale, or if the test-run path does not support the expected skb context.

## Test/build signals
Passing requires skeleton load, valid program FD, successful test-run calls, `-EFAULT` for offset `-1`, and zero for offset `10`.
