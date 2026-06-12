# Research: sources/linux/net/ipv4/netfilter/ipt_rpfilter.c

## Purpose
Implements the IPv4 `rpfilter` xtables match, checking whether a reverse route for the packet source would use the incoming interface or otherwise pass configured loose/local exceptions.

## Important APIs/Data Structures
Registers `rpfilter_mt_reg`, an `xt_match` named `"rpfilter"` for IPv4 prerouting. Payload is `struct xt_rpfilter_info` with flags such as `XT_RPFILTER_INVERT`, `XT_RPFILTER_ACCEPT_LOCAL`, `XT_RPFILTER_LOOSE`, and `XT_RPFILTER_VALID_MARK`.

## Control Flow
The match accepts loopback packets according to inversion, handles zeronet source packets aimed at broadcast/local multicast, builds a reverse `flowi4` from source/destination, optional skb mark, DSCP, l3mdev, and namespace UID, then calls `fib_lookup`. The reverse route must be unicast, or local if `ACCEPT_LOCAL` is set, and must use the ingress device unless loose mode is enabled. Checkentry rejects unknown flags and limits use to `raw` or `mangle` tables.

## Dependencies
Depends on IPv4 FIB lookup, route result helpers, l3mdev, x_tables, skb/netdevice metadata, and the `xt_rpfilter` userspace ABI.

## Integration Points
Used by iptables legacy or nft compatibility in prerouting raw/mangle paths, before later filtering decisions. Kconfig requires raw/mangle or nft compatibility support.

## Risks
Reverse-path behavior is sensitive to policy routing, l3mdev, marks, local routes, multicast/broadcast addresses, and link-state-ignore semantics. Table restriction matters because later hooks may have already transformed routing context. Incorrect inversion handling can silently invert firewall policy.

## Test/Build Signals
Runtime tests should cover strict versus loose mode, valid-mark routing, local-source acceptance, loopback packets, broadcast/multicast corner cases, table restriction errors, and ingress-interface mismatch failures.
