# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/flow_dissector_classification.c

## Purpose
Performs end-to-end classification tests for the BPF flow dissector by sending constructed UDP packets through loopback, tunnels, filters, and address configurations.

## Important APIs/Data Structures
Defines `struct test_configuration`, raw packet builders for IPv4/IPv6, UDP, GUE, and GRE, global packet buffer `buf`, `bpf_flow` skeleton, `tc` filter setup, raw sockets, and network helper functions.

## Control Flow
Global setup opens/loads `bpf_flow`, enters a namespace, configures sysctls, attaches the flow dissector, and populates its jump table. Each subtest configures addresses or tunnel devices, builds packets for selected source ports, transmits several packets, polls a UDP receiver, validates delivered counts, and tears down filters or tunnels.

## Dependencies
Requires raw sockets, loopback address manipulation, `tc`, IPIP/GRE tunnel support, netns helpers, libbpf, `bpf_util.h`, and generated `bpf_flow.skel.h`.

## Integration Points
Links flow dissector decisions to actual socket delivery, TC drop filters, port-range behavior, tunnel encapsulation, DS field handling, and BPF tail-call program array setup.

## Risks
Highly environment-sensitive: missing `tc`, tunnel modules, IPv6 support, or permissions can fail setup. Timing uses polling with bounded timeouts. Packet builder offsets must match encapsulation configuration.

## Test/Build Signals
Passing signals are successful global attach/configuration, per-subtest setup success, expected receive counts for first/second/third source ports, and clean teardown of addresses, filters, and tunnel devices.
