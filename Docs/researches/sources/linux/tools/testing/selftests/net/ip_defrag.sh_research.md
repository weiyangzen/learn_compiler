# Research: sources/linux/tools/testing/selftests/net/ip_defrag.sh

## Purpose
This wrapper runs the `ip_defrag` binary through the key IPv4, IPv6, overlap, and IPv6 conntrack reassembly scenarios inside a dedicated network namespace.

## Important APIs and Data Structures
It creates one generated namespace in `NETNS`, loads `nf_defrag_ipv6`, tunes IPv4 and IPv6 fragment thresholds and timeouts, tunes netfilter fragment reassembly thresholds, increases IPv6 route cache size, and adds an `ip6tables` conntrack rule for the conntrack path.

## Control Flow
The script sets up the namespace and sysctls, runs `./ip_defrag -4`, `-4o`, `-6`, and `-6o`, installs an IPv6 conntrack rule, then runs `./ip_defrag -6` and `./ip_defrag -6op`. Cleanup deletes the namespace on exit.

## Dependencies
It depends on `/bin/sh`, iproute2, sysctl, modprobe, `ip6tables`, `nf_defrag_ipv6`, netfilter conntrack support, root privileges, and the compiled `ip_defrag` binary.

## Integration Points
The wrapper provides the environment that makes `ip_defrag.c` deterministic enough for selftests: short fragment queue timeouts, high memory thresholds, and optional conntrack reassembly coverage.

## Risks
Missing `ip6tables` or conntrack modules cause hard failure rather than skip. Namespace cleanup is simple and assumes setup reached the namespace creation point.

## Test/Build Signals
Successful execution prints each scenario label and ends with `all tests done`; the C binary prints seeds and `PASS`. Any command failure exits nonzero due to `set -e`.
