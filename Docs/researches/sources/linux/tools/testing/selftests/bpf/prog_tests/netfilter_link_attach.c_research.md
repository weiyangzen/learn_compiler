# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/netfilter_link_attach.c

## Purpose
Validates BPF netfilter link attachment option validation, link-info reporting, duplicate attach rejection, destruction, and reattach.

## Important APIs/data structures
Uses `test_netfilter_link_attach.skel.h`, `bpf_program__attach_netfilter`, `bpf_link_get_info_by_fd`, `struct bpf_netfilter_opts`, and a table of `nf_link_test` cases covering invalid and valid protocol family/hook/priority/flag combinations.

## Control flow
The test loads the skeleton and iterates the table as subtests. For invalid cases it expects attach failure. For valid IPv4 and IPv6 cases it expects attach success, verifies `BPF_LINK_TYPE_NETFILTER` info fields, checks a second identical attach fails, destroys the first link, reattaches successfully, verifies info again, and destroys the second link.

## Dependencies
Requires netfilter BPF link support, netfilter protocol constants, and generated skeleton.

## Integration points
Targets libbpf netfilter attach API and kernel BPF link metadata reporting.

## Risks
Expected invalid cases encode current netfilter BPF policy, including lack of `NFPROTO_INET` support. Policy changes could require updates.

## Test/build signals
A pass requires all invalid options to fail, valid attaches to succeed, link info to match configured options, duplicate attach to fail, and reattach after destroy to succeed.
