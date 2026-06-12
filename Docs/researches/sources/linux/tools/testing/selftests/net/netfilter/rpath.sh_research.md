# Research: sources/linux/tools/testing/selftests/net/netfilter/rpath.sh

## Purpose
This shell selftest verifies reverse path filtering semantics for legacy xtables `rpfilter` and nftables `fib ... oif exists` matches. It covers both normal traffic and deliberately martian traffic, then repeats under a VRF.

## Important APIs/Data Structures
The test uses two namespaces, `ns1` and `ns2`, a veth `v0`, a dummy `d0`, static IPv4/IPv6 addresses, and permanent IPv6 neighbors. It conditionally configures `iptables`, `ip6tables`, and `nft` rules. Assertion helpers check whether relevant rules still have zero counters.

## Control Flow
After selecting available firewall tools, the script sets up a standard bidirectional path and a martian path where replies would route through `d0`. It installs rpfilter/fib rules in `ns2`, runs `testrun()`, then creates a VRF in `ns2`, enslaves `v0`, and repeats. Each run clears counters, sends martian pings that must fail rpfilter, then sends regular pings that must pass.

## Dependencies
It sources `lib.sh` and requires `ip`, `ping`, at least one of `iptables`, `ip6tables`, or `nft`, plus kernel support for namespaces, dummy/veth devices, IPv6, and optionally VRF.

## Integration Points
The script bridges legacy iptables extension behavior and nftables fib expressions for the same reverse path concept. It validates behavior before and after VRF route-domain changes.

## Risks
The test uses exact counter parsing from `iptables -vS` and `nft list chain`; output format changes can affect it. IPv6 neighbor setup is manual to avoid lookup effects, so link-layer setup failures will invalidate later assertions.

## Test/Build Signals
Success prints `PASS: netfilter reverse path match works as intended`. Any failed expectation calls `die()` and exits immediately with a `FAIL:` message.
