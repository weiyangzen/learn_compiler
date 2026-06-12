# Research: sources/linux/net/netfilter/xt_AUDIT.c

## Purpose
`xt_AUDIT.c` implements the `AUDIT` target, which emits audit records for packets that match a rule while allowing rule traversal to continue.

## Important APIs/Data Structures
The target consumes `struct xt_audit_info` and validates its `type` against `XT_AUDIT_TYPE_MAX`. Runtime logging uses `audit_log_start()`, `audit_log_format()`, `audit_log_nf_skb()`, and `audit_log_end()`.

## Control Flow
The normal target starts an audit buffer if auditing is enabled, records the skb mark and packet metadata, ends the record, and returns `XT_CONTINUE`. The bridge variant wraps the same logger and returns `EBT_CONTINUE`. Checkentry rejects out-of-range audit types.

## Dependencies
It depends on Linux audit support, skb metadata, x_tables, IPv4/IPv6 packet helpers, and bridge/ARP family constants.

## Integration Points
The module registers `AUDIT` for `NFPROTO_UNSPEC` and `NFPROTO_BRIDGE`, covering iptables, ip6tables, arptables, and ebtables aliases.

## Risks
Audit allocation happens in atomic context and can fail silently by continuing. The `type` value is only validated, not used by the target body, so userspace semantics depend on audit consumers.

## Test/Build Signals
Build with audit and bridge netfilter enabled. Test rule insertion for valid and invalid types and confirm audit records include packet metadata while verdicts continue.
