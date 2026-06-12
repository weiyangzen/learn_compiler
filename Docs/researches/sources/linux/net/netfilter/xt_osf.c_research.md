# Research: sources/linux/net/netfilter/xt_osf.c

## Purpose
`xt_osf.c` implements the `osf` match for passive operating-system fingerprint matching.

## Important APIs/data structures
The match consumes `struct xt_osf_info` and delegates fingerprint evaluation to the netfilter OS fingerprinting core. `xt_osf_mt()` is the wrapper match, and `xt_osf_match` is the registered xtables descriptor.

## Control flow
Packet matching passes skb context and match options to the OS fingerprinting helper and returns its result. Module init registers the match; exit unregisters it.

## Dependencies
Dependencies include x_tables and netfilter OS fingerprinting support. Signature database management and most matching logic live outside this file.

## Integration points
Aliases `ipt_osf` and `ip6t_osf` expose the match. It integrates passive TCP fingerprint data into iptables policy.

## Risks
Accuracy depends on fingerprint database quality and visible TCP option/header fields. Crafted packets can imitate other fingerprints. This wrapper is sensitive to OSF core API changes.

## Test/build signals
Build requires OSF support and xtables. Tests should verify registration, matching with known fingerprints, no-match behavior, userspace options/inversion, IPv4/IPv6 aliases, and malformed TCP option handling through the OSF core.
