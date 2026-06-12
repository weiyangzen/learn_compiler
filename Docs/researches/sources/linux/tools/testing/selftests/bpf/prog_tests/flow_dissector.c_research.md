# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/flow_dissector.c

## Purpose
Validates BPF flow dissector parsing across direct test-run, skb-less tap-device execution, indirect tail-call execution, and namespace attachment rules.

## Important APIs/Data Structures
Defines packed packet structs for IPv4, IPv6, VLAN, fragments, IP-in-IP, and GRE; a `struct test` table with expected `struct bpf_flow_keys`; and uses `bpf_flow.skel.h`, `BPF_FLOW_DISSECTOR`, TUN/TAP ioctls, program arrays, and `bpf_prog_test_run_opts()`.

## Control Flow
The namespace test checks root and non-root netns attach exclusivity. Tap helpers create and bring up a TAP interface, send table-driven packets, and compare map-recorded flow keys. Direct and indirect attach paths load the skeleton, optionally initialize the jump table, run each packet, and validate return values and parsed keys.

## Dependencies
Depends on libbpf, network selftest helpers, `/dev/net/tun`, network namespace support, generated `bpf_flow` skeleton, and predefined packet samples from `network_helpers.h`.

## Integration Points
Covers flow dissector attach semantics, `bpf_flow_keys` ABI, program-array tail calls, packet test-run, TAP transmit paths, and network namespace ownership rules.

## Risks
Requires privileges for network namespace and TAP setup. Packet structs and expected offsets must stay synchronized with kernel dissector semantics. Namespace attach tests are sensitive to leaked flow-dissector attachments.

## Test/Build Signals
Passing signals include exact `bpf_flow_keys` matches, expected `BPF_OK`/continuation/drop returns, successful program-array initialization, and correct `EEXIST`-style namespace attach refusal behavior.
