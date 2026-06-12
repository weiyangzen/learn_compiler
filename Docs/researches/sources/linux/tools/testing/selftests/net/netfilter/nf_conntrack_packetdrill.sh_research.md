# Research: sources/linux/tools/testing/selftests/net/netfilter/nf_conntrack_packetdrill.sh

## Purpose
`nf_conntrack_packetdrill.sh` replays packetdrill scenarios for TCP conntrack edge cases over IPv4 and IPv6.

## Important APIs/Data Structures
It lists six `.pkt` scenarios under `packetdrill/`, sets `NFCT_IP_VERSION` and `xtables` environment variables per family, and runs packetdrill under `unshare -n` with a per-test timeout and tolerance.

## Control Flow
The script checks `conntrack`, `iptables`, `ip6tables`, loads `tun` and `nf_conntrack`, verifies packetdrill with `--dry_run`, then loops over each scenario and both `ipv4` and `ipv6`. Failures set `ret=1` but the loop continues.

## Dependencies
It requires packetdrill, conntrack tooling, iptables/ip6tables, tun and nf_conntrack modules, and the `packetdrill` test data installed by the Makefile.

## Integration Points
Packetdrill files encode the actual packet-level expectations; this wrapper supplies namespace isolation, family selection, MTU, and environment variables used by the packetdrill scripts.

## Risks
The function `run_one_test_file()` receives a filename but calls `run_packetdrill packetdrill/"$f"`, relying on the global loop variable. This works in the current loop but is fragile. Packetdrill availability commonly controls skip behavior.

## Test/Build Signals
Each scenario/family prints `OK` or `FAIL`. The script exits nonzero if any replay fails.
