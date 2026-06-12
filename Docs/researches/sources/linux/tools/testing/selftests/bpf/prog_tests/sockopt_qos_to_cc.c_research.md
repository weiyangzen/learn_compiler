# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/sockopt_qos_to_cc.c

## Purpose
This file tests a cgroup sockopt program that maps an IPv6 traffic-class setting to a TCP congestion-control change. It verifies that setting `IPV6_TCLASS` through the socket triggers BPF logic that changes `TCP_CONGESTION` to `reno`.

## Important APIs/data structures
The file uses the `sockopt_qos_to_cc` skeleton, `test__join_cgroup`, `bpf_program__attach_cgroup`, `setsockopt`, and `getsockopt`. Important socket options are `SOL_TCP/TCP_CONGESTION` and `SOL_IPV6/IPV6_TCLASS`; congestion-control strings use a 16-byte buffer matching `TCP_CA_NAME_MAX`.

## Control flow
`test_sockopt_qos_to_cc()` joins a cgroup, loads the skeleton, stores page size in BSS, creates an IPv6 stream socket, sets the initial congestion control to `cubic`, attaches the sockopt program, and calls `run_setsockopt_test()`. The helper sets `IPV6_TCLASS` to `0x2D`, then reads `TCP_CONGESTION` and asserts that it became `reno`.

## Dependencies
Dependencies include cgroup sockopt support, IPv6 TCP sockets, availability of the `cubic` and `reno` congestion control algorithms, and generated skeleton support for `sockopt_qos_to_cc`.

## Integration points
The test ties socket option mutation to cgroup BPF and kernel TCP congestion control state. It uses the selftest cgroup path `/sockopt_qos_to_cc` and skeleton link storage for cleanup.

## Risks
Runtime can fail on kernels or configurations without the requested congestion control algorithms. The test also assumes the BPF program can rewrite TCP congestion control as a side effect of an IPv6 QoS setsockopt.

## Test/build signals
Passing signals are successful socket creation, successful initial `TCP_CONGESTION` set to `cubic`, successful cgroup program attach, successful `IPV6_TCLASS` setsockopt, and a final `TCP_CONGESTION` string equal to `reno`.
