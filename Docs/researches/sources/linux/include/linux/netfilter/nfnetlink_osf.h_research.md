# Research: sources/linux/include/linux/netfilter/nfnetlink_osf.h

## Purpose
Declares operating-system fingerprint matching support used by netfilter OSF rules and nfnetlink-managed fingerprint tables.

## Important APIs/Data Structures
`osf_fmatch_states` distinguishes wrong, exact, and option-mismatch fingerprint results. `nf_osf_fingers[2]` is the global fingerprint list array. `nf_osf_finger` stores an RCU/list node plus a UAPI user fingerprint. `nf_osf_data` returns genre/version metadata. `nf_osf_match()` and `nf_osf_find()` perform packet matching.

## Control Flow
Fingerprint tables are managed elsewhere; packet classification calls `nf_osf_match()` or `nf_osf_find()` with skb, family, hook/device context, TTL policy, and fingerprint list. Matching fills metadata for rule decisions.

## Dependencies
Includes UAPI OSF structures and relies on skb, device, net namespace, list, and RCU types from consumers.

## Integration Points
Integrates xtables/nftables OS fingerprint matches with nfnetlink-loaded fingerprints.

## Risks
OS fingerprint matching depends on TCP header option details and TTL policy; overly permissive matching can misclassify hosts. Fingerprint lists are RCU-protected and require correct lifetime handling.

## Test/Build Signals
Builds with OSF netfilter support. Tests should include exact option matches, option mismatches, TTL check modes, IPv4/IPv6 families where supported, and live fingerprint table updates.
