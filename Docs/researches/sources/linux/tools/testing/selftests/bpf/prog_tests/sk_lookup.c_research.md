# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/sk_lookup.c

## Purpose
This selftest validates the `BPF_SK_LOOKUP` netns attach point for IPv4 and IPv6 TCP/UDP socket lookup. It covers attaching, detaching, querying, redirecting lookup to selected sockets, drop decisions, `bpf_sk_assign()` behavior, reuseport interaction, and multi-program lookup ordering. The test intentionally runs inside a dedicated network namespace with loopback IPv6 addresses configured so socket selection is deterministic.

## Important APIs/data structures
Key data structures are `struct test`, which describes redirect/drop matrix cases, `struct inet_addr`, `struct cb_opts`, and `struct test_multi_prog`. Important helpers include `attach_lookup_prog()`, `make_server()`, `update_lookup_map()`, `tcp_echo_test()`, `udp_echo_test()`, and `fill_sk_lookup_ctx()`. The BPF side is provided by `test_sk_lookup.skel.h`, with programs such as `redir_port`, `redir_ip4`, `redir_ip6`, `select_sock_a`, `lookup_drop`, `reuseport_drop`, and several `sk_assign_*` and `multi_prog_*` variants.

## Control flow
`test_sk_lookup()` switches into a fresh netns, loads the skeleton, and calls `run_tests()`. `query_lookup_prog()` attaches multiple lookup programs to the current netns and verifies `bpf_prog_query()` ordering and link info after detach. `test_redirect_lookup()` iterates a large matrix of TCP/UDP, IPv4/IPv6, address rewrite, port rewrite, IPv4-mapped IPv6, and reuseport cases; each case creates server sockets, stores them in a BPF sock map, connects a client to the external tuple, and checks echo traffic reaches the expected server. Drop tests verify `ECONNREFUSED` paths. `test_sk_assign_helper()` uses `bpf_prog_test_run_opts()` against synthetic `bpf_sk_lookup` context and live sockets to verify `bpf_sk_assign()` edge cases. `test_multi_prog_lookup()` attaches two lookup programs and validates both ran and the combined decision.

## Dependencies
The file depends on libbpf, `test_progs.h`, `bpf_util.h`, `cgroup_helpers.h`, `network_helpers.h`, `testing_helpers.h`, the `ip` command, `unshare(CLONE_NEWNET)`, loopback configuration, `SO_COOKIE`, `SO_REUSEPORT`, `SO_ATTACH_REUSEPORT_EBPF`, and generated BPF skeleton code.

## Integration points
It integrates with BPF netns links through `bpf_program__attach_netns()`, sockmap updates with socket FDs as values, reuseport BPF selection via socket options, and the test runner's subtest framework. It also exercises `bpf_prog_query()` and `bpf_link_info` for netns-attached programs.

## Risks
The test is sensitive to netns privileges, `ip` tool availability, loopback setup, kernel support for `BPF_SK_LOOKUP`, reuseport behavior, and UDP asynchronous error delivery. TCP and UDP paths have different failure observation mechanics. The large matrix can hide failures if cleanup is incomplete, and connected UDP reuseport sockets are intentionally included because that path has historically differed from regular lookup.

## Test/build signals
Success is indicated by all `test__start_subtest()` cases passing without assertion failures, client/server echo success for redirect cases, expected `ECONNREFUSED` for drop cases, correct socket cookies in `bpf_prog_test_run_opts()`, and expected program IDs from `bpf_prog_query()`. Build requires the matching `test_sk_lookup.bpf.c` skeleton to be generated.
