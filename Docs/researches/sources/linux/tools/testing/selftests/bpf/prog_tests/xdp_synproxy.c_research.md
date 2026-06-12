# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/xdp_synproxy.c

## Purpose
Tests the `xdp_synproxy` userspace control tool and BPF path in both XDP and TC modes by establishing a TCP connection through a SYNPROXY setup.

## Important APIs/Data Structures
Uses shell helpers through `SYS` and `SYS_OUT`, `escape_str`, `expect_str`, netns setup, veth, ethtool, iptables-legacy SYNPROXY rules, `start_server`, `connect_to_fd`, and parsing of TC filter program IDs.

## Control Flow
`test_synproxy()` creates a namespace and veth, disables TX checksum offload, optionally attaches a dummy XDP program for veth, configures TCP syncookies and iptables SYNPROXY rules, runs `./xdp_synproxy` to verify zero SYNACKs, starts a server, connects from the root namespace, accepts the connection, reruns the control tool, and expects one generated SYNACK. `test_xdp_synproxy()` runs both XDP and TC modes.

## Dependencies
Depends on `xdp_synproxy` binary, `xdp_dummy.bpf.o`, netns/veth, ethtool, iptables-legacy, SYNPROXY/netfilter modules, and `network_helpers.h`.

## Integration Points
Integrates BPF SYN proxying with netfilter SYNPROXY policy, TC or XDP attachment, and userspace control/stat reporting.

## Risks
Very environment sensitive: missing iptables-legacy, SYNPROXY support, checksum offload handling, or TC output format changes can fail the test. Expected command output is exact.

## Test/Build Signals
Success is exact initial output `"Total SYNACKs generated: 0\n"`, a successful TCP connect/accept, and exact final output `"Total SYNACKs generated: 1\n"` for both XDP and TC paths.
