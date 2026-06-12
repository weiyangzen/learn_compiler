# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/check_mtu.c

## Purpose
Verifies BPF MTU helper behavior for XDP and TC-style program test runs, including link attachment metadata on loopback.

## Important APIs/data structures
Uses `test_check_mtu` skeleton, `bpf_program__attach_xdp`, `bpf_link_get_info_by_fd`, `bpf_prog_test_run_opts`, and `/sys/class/net/lo/mtu`. Constants use loopback ifindex `1`.

## Control flow
The attach subtest loads the skeleton, attaches an XDP program to loopback, checks link type and ifindex, then detaches. Other paths read the loopback MTU and test helper return behavior by running BPF programs with synthetic packet contexts and expected MTU values.

## Dependencies
Requires XDP link support, loopback interface availability, BPF helper support, and the generated skeleton.

## Integration points
Connects kernel link metadata, network-device MTU state, and BPF program test-run execution.

## Risks
Loopback ifindex and MTU assumptions may fail in unusual network namespaces.

## Test/build signals
Success includes `BPF_LINK_TYPE_XDP`, ifindex `1`, successful program test runs, and expected MTU comparisons.
