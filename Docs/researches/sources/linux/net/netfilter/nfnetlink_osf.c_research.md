# Research: sources/linux/net/netfilter/nfnetlink_osf.c

## Purpose
`nfnetlink_osf.c` implements passive TCP OS fingerprint storage and matching. Userspace loads and removes fingerprints through nfnetlink; packet matching code compares SYN packet length, TTL, TCP options, window scaling formulas, and DF state to identify a remote OS genre/version.

## Important APIs/Data Structures
- `nf_osf_fingers[2]` is exported and indexed by the IPv4 DF bit.
- `struct nf_osf_hdr_ctx` caches parsed TCP/IP header values used by matching.
- `nf_osf_match()` performs rule-oriented matching and optional logging.
- `nf_osf_find()` returns the first matching genre/version in `struct nf_osf_data`.
- `nfnl_osf_callbacks[]` registers ADD and REMOVE commands under `NFNL_SUBSYS_OSF`.

## Control Flow
Header setup reads the TCP header, requires SYN, records total length, DF flag, window, and TCP options. Matching first filters by total length and TTL mode, then validates option count/length/order, extracts MSS when present, and checks window size according to the fingerprint's WSS mode. ADD validates capability, create flag, fingerprint option lengths, WSS fields, and NUL-terminated strings before inserting into the DF-specific list. REMOVE finds an exact fingerprint match and deletes it with RCU freeing.

## Dependencies
The module depends on IPv4/TCP skb parsing, nfnetlink, RCU lists, capability checks, x_tables/netfilter OSF headers, and nf_log for optional match logging.

## Integration Points
Other netfilter match code can call `nf_osf_match()` or `nf_osf_find()` against the exported fingerprint lists. Userspace manages fingerprints through `NFNL_SUBSYS_OSF`.

## Risks
The implementation assumes well-formed userspace fingerprints but still validates option lengths, WSS mode, modulo divisor, and string termination. Only TCP SYN packets are considered. Lists are global in this file rather than per net namespace. Removal requires an exact binary fingerprint match.

## Test/Build Signals
Runtime checks include adding duplicate fingerprints with and without exclusive create, removing entries, matching SYN packets with TTL modes, option-length mismatches, MSS-derived WSS matches, and logging first/all matches. Build exposes `MODULE_ALIAS_NFNL_SUBSYS(NFNL_SUBSYS_OSF)` and exported match/find symbols.
