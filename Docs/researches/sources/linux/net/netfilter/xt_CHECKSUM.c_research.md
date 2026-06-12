# Research: sources/linux/net/netfilter/xt_CHECKSUM.c

## Purpose
`xt_CHECKSUM.c` implements the `CHECKSUM` target for filling skb checksums, mainly for packets that leave with `CHECKSUM_PARTIAL` but are not GSO.

## Important APIs/Data Structures
It consumes `struct xt_CHECKSUM_info` with `XT_CHECKSUM_OP_FILL`. Runtime work is a small wrapper around `skb_checksum_help()`.

## Control Flow
The target checks whether the skb is `CHECKSUM_PARTIAL` and not GSO, then completes the checksum and continues. Checkentry rejects unsupported or empty operations and warns if the rule is not constrained to UDP, though it still accepts such rules.

## Dependencies
The file depends on x_tables, skb checksum support, and IPv4/IPv6 table entry structures for protocol validation.

## Integration Points
The target registers as `CHECKSUM` in the mangle table for IPv4 and, when enabled, IPv6.

## Risks
The module logs a warning rather than rejecting broad usage, so misconfigured rules can run on unexpected protocols. `skb_checksum_help()` failures are ignored by the target body.

## Test/Build Signals
Build with IPv4 and optional IPv6 iptables. Test UDP OUTPUT-style rules, unsupported operation masks, partial-checksum skbs, and non-GSO/GSO behavior.
