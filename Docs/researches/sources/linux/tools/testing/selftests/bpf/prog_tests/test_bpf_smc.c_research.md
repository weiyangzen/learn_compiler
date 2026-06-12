# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/test_bpf_smc.c

## Purpose
This file tests BPF-assisted SMC protocol selection and fallback policy. It models a service topology with loopback addresses and a BPF policy map that blocks SMC for selected source/destination pairs, then verifies BPF counters for SMC attempts and fallbacks.

## Important APIs/data structures
`struct smc_policy_ip_key` and `struct smc_policy_ip_value` define the BPF map key/value for source IP, destination IP, and mode. Non-s390x builds include generic netlink helpers to query `SMC_GEN_NETLINK` and add/remove a test UEID. `struct network_helper_opts` supplies a post-socket bind callback so client sockets use specific loopback source addresses. The generated `bpf_smc` skeleton provides the `smc_policy_ip` map and counters `smc_cnt`/`fallback_cnt`.

## Control flow
`test_bpf_smc()` sets up UEID and a named network namespace, adding `127.0.1.0/8` and `127.0.2.0/8` to loopback. The `topo` subtest loads and attaches the skeleton, writes `/proc/sys/net/smc/hs_ctrl` to `linkcheck`, inserts block rules for risky or short-link paths, and opens TCP links for several source/destination/service combinations. After each group of links it checks accumulated SMC and fallback counters. Cleanup removes UEID and frees the namespace.

## Dependencies
The test depends on SMC kernel support, SMC generic netlink family availability except on s390x's default SEID path, loopback addresses, `/proc/sys/net/smc/hs_ctrl`, `network_helpers.h`, and generated `bpf_smc.skel.h`.

## Integration points
It integrates BPF fmod_ret/socket protocol modification behavior, SMC userspace/kernel control through sysctl and generic netlink, BPF map policy updates, and socket connection helpers. The policy map simulates real routing/service constraints.

## Risks
If SMC support or generic netlink UEID operations are unavailable, setup skips the test. The test mutates global SMC control state and assumes the named UEID can be safely added/removed. It uses fixed loopback aliases and service ports, which can conflict inside the namespace if reused.

## Test/build signals
Passing requires UEID setup, namespace setup, skeleton load/attach, policy map updates, successful connections, and exact `smc_cnt`/`fallback_cnt` values. Build requires SMC-related constants or local definitions plus the generated skeleton.
