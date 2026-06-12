# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/netns_cookie.c

## Purpose
Tests `bpf_get_netns_cookie` across sockops, sk_msg, TCX, and cgroup skb contexts, comparing BPF-observed cookies against `getsockopt(SO_NETNS_COOKIE)`.

## Important APIs/data structures
Uses `netns_cookie_prog.skel.h`, cgroup attach, `BPF_SK_MSG_VERDICT`, `BPF_TCX_INGRESS`, maps `sockops_netns_cookies` and `sk_msg_netns_cookies`, and BSS cookie fields for TCX and cgroup skb.

## Control flow
The test loads the skeleton, joins `/netns_cookie`, attaches sockops, sk_msg verdict, TCX ingress on loopback ifindex 1, and cgroup skb programs. It starts an IPv6 TCP server, connects a client, sends a message, reads map cookies keyed by the client fd, obtains the expected cookie via `getsockopt`, and compares all BPF-observed contexts. TCX is detached with `bpf_prog_detach_opts` in cleanup.

## Dependencies
Requires cgroup, sk_msg, TCX ingress, loopback ifindex 1, local IPv6 TCP, `SO_NETNS_COOKIE`, and generated skeleton.

## Integration points
Covers one helper across several BPF program types and attachment APIs in a single socket flow.

## Risks
The test assumes loopback ifindex is 1. Cleanup attempts TCX detach even after earlier attach failures, which is covered by assertion in the cleanup path.

## Test/build signals
Passing signals are matching cookie values for sockops, sk_msg, TCX init/current netns, and cgroup skb init/current netns.
