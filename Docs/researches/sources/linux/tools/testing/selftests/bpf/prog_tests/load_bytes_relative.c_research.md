# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/load_bytes_relative.c

## Purpose
Validates `bpf_skb_load_bytes_relative` behavior from a cgroup skb egress program. It triggers the BPF program with a local TCP connection and checks a result map for success.

## Important APIs/data structures
Uses raw libbpf object loading via `bpf_prog_test_load("./load_bytes_relative.bpf.o", BPF_PROG_TYPE_CGROUP_SKB, ...)`, map lookup through `test_result`, and cgroup attach through `bpf_prog_attach(..., BPF_CGROUP_INET_EGRESS, BPF_F_ALLOW_MULTI)`.

## Control flow
The test joins `/load_bytes_relative`, starts an IPv4 TCP server, loads the BPF object, finds `test_result` and the `load_bytes_relative` program, attaches the program to cgroup egress, connects a client, closes it, then reads key zero from the result map and expects value `1`.

## Dependencies
Requires cgroup test support, local networking helpers, the compiled `load_bytes_relative.bpf.o`, and cgroup skb attach support.

## Integration points
Integrates with cgroup attachment infrastructure and uses a real socket send path rather than `bpf_prog_test_run`. It is a host-side harness for the BPF program object.

## Risks
Failures can come from cgroup setup, server creation, object lookup, attach permission, or local TCP behavior. The cleanup path closes the object, server, and cgroup but does not detach explicitly, relying on object/fd lifetime.

## Test/build signals
A pass requires successful cgroup join, object load, egress attach, client connection, and a `test_result[0]` value of `1`.
