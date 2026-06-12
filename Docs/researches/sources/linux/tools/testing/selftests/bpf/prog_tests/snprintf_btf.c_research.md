# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/snprintf_btf.c

## Purpose
This serial test verifies that `bpf_snprintf_btf()` can format BTF-described values from a receive-path BPF program and that all BPF-side subtests run.

## Important APIs/data structures
The test uses the `netif_receive_skb` skeleton and BSS fields `skip`, `ret`, `num_subtests`, and `ran_subtests`. It relies on `bpf_snprintf_btf()` and BPF-side subtest accounting.

## Control flow
`serial_test_snprintf_btf()` opens, loads, and attaches the skeleton, then runs `ping -c 1 127.0.0.1` to trigger packet receive processing. If BPF sets `skip`, the test marks itself skipped because `__builtin_btf_type_id` is unavailable. Otherwise it asserts a positive helper return value, at least one subtest ran, and all expected subtests ran.

## Dependencies
Dependencies include loopback networking, the `ping` command, BTF support, compiler support for BTF type IDs in the BPF program, and the generated `netif_receive_skb` skeleton.

## Integration points
It integrates network receive events with BPF-side BTF formatting checks and user-space result aggregation through skeleton BSS.

## Risks
Environment can fail the test if `ping` is unavailable or blocked. Toolchain support can cause a deliberate skip. Kernel BTF or helper behavior changes can affect BPF-side subtest count and return values.

## Test/build signals
Passing requires skeleton load/attach, successful ping, `ret > 0`, `ran_subtests > 0`, and `ran_subtests == num_subtests`. A skip is expected when the BPF program reports missing `__builtin_btf_type_id`.
