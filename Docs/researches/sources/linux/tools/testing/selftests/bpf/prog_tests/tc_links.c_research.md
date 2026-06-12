# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/tc_links.c

## Purpose
This selftest validates BPF link based TCX attachment behavior for SCHED_CLS programs. It covers basic ingress/egress links, ordering before/after existing programs, revision checks, replacement through link update, invalid flag combinations, prepend/append operations, device cleanup, coexistence with classic TC chains, ingress qdisc interaction, and device removal.

## Important APIs/data structures
- `bpf_program__attach_tcx()` creates persistent `struct bpf_link` objects for TCX.
- `bpf_prog_query_opts()` reports program ids, link ids, counts, and revision numbers.
- `bpf_link__update_program()` replaces the program behind an existing link.
- `bpf_link__detach()` removes individual links.
- `bpf_tcx_opts` uses fields such as `flags`, `relative_fd`, `relative_id`, and `expected_revision`.
- `struct qdisc_req` and `qdisc_replace()` build rtnetlink qdisc messages for ingress/clsact scenarios.

## Control flow
Each public `test_ns_tc_links_*()` function runs a scenario for `BPF_TCX_INGRESS`, `BPF_TCX_EGRESS`, or both. Most helpers open the `test_tc_link` skeleton, set expected attach types on the selected programs, load it, attach several programs using TCX link options, query the resulting chain, send a loopback ping, and assert BSS `seen_tc*` flags. Cleanup destroys the skeleton and checks that no programs remain attached. Later scenarios add classic TC filters, veth devices, ingress qdiscs, and qdisc replacement to verify mixed old/new TC behavior.

## Dependencies
The file depends on `test_tc_link.skel.h`, `tc_helpers.h`, `netlink_helpers.h`, libbpf link APIs, rtnetlink helpers, `ip`/`tc` shell commands, and the loopback interface. Some cases create veth devices and require network administration privileges.

## Integration points
These tests exercise the kernel's TCX multi-program chain API through libbpf's link abstraction and compare it with classic TC hook/filter behavior. The BSS flags in the BPF skeleton provide packet-path evidence after `ping` traffic.

## Risks
The tests are stateful and depend on clean TC state on loopback and temporary veth names. Revision expectations are intentionally strict; any kernel change to revision accounting can break assertions. Mixed classic TC and TCX cleanup order is a major risk area and is explicitly tested by alternate teardown paths.

## Test/build signals
Passing signals include exact program/link id ordering, expected revision increments, successful pings with the right BSS flags set, zero attachment counts after cleanup, and correct behavior after device deletion or qdisc replacement.
