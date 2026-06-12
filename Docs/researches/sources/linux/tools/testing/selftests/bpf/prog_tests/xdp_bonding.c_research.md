# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/xdp_bonding.c

## Purpose
Exercises XDP support on bonding devices, including master/slave attach exclusions, nested bonds, feature propagation, traffic distribution by mode/policy, multi-redirect behavior, policy compatibility, and a no-up redirect crash regression.

## Important APIs/Data Structures
Uses skeleton bundle `struct skeletons` for `xdp_dummy`, `xdp_tx`, and `xdp_redirect_multi_kern`, `bpf_program__attach_xdp`, `bpf_xdp_attach`, `bpf_xdp_detach`, `bpf_xdp_query`, raw AF_PACKET sends, namespace switching with `setns`, and bond mode/policy lookup tables.

## Control Flow
`serial_test_xdp_bonding()` loads skeletons, captures root netns, and runs subtests. Helpers create bond/veth topologies, attach XDP programs, send UDP packets, inspect `/proc/net/dev`, populate devmaps, query feature flags, and clean up links/namespaces after each scenario.

## Dependencies
Depends on bonding, veth, vxlan, netns support, `ip`, CAP_NET_ADMIN, `network_helpers.h`, `xdp_dummy.skel.h`, `xdp_tx.skel.h`, `xdp_redirect_multi_kern.skel.h`, and kernel netdev XDP feature reporting.

## Integration Points
Integrates XDP attachment and redirect with Linux bonding driver behavior and selftest namespace orchestration.

## Risks
High environment sensitivity: bonding module/options, netns cleanup, feature-flag changes, packet counter timing, and link state all affect outcomes. Raw packet distribution assertions depend on bond hashing policy.

## Test/Build Signals
Success includes expected attach acceptance/rejection, no crash for nested/no-up cases, exact feature-flag transitions, packet counters matching distribution expectations, failed policy change while XDP is loaded, and successful redirect behavior.
