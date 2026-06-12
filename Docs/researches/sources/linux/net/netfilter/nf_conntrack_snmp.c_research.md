# Research: sources/linux/net/netfilter/nf_conntrack_snmp.c

## Purpose
This module implements the SNMP broadcast conntrack helper. It supports SNMP service discovery/replies over IPv4 UDP port 161 and delegates NAT rewriting to an optional SNMP NAT hook.

## Important APIs/Data Structures
- `snmp_conntrack_help()` is the helper callback.
- `nf_conntrack_broadcast_help()` creates or refreshes broadcast reply tracking using the module timeout.
- `nf_nat_snmp_hook` is an exported RCU function pointer for NAT-specific processing.
- `exp_policy` permits one expected reply, with timeout initialized from the module parameter.
- `helper` is the registered IPv4 UDP conntrack helper named `snmp`.

## Control Flow
For each helper invocation, the module calls `nf_conntrack_broadcast_help()` with the configured timeout to handle broadcast master/reply behavior. It then dereferences the NAT hook under RCU; if NAT is active on the conntrack and the hook exists, it returns the hook verdict. Otherwise it accepts the packet.

## Dependencies
Dependencies include conntrack helper and expectation APIs, broadcast helper support, UDP/IP protocol constants, module parameter handling, and optional NAT hook provider.

## Integration Points
The module registers one IPv4 UDP helper for source port 161. It exports `nf_nat_snmp_hook` for a NAT module and uses `MODULE_ALIAS_NFCT_HELPER("snmp")` for helper autoloading.

## Risks
The helper is IPv4-only and does not parse SNMP payloads itself. Timeout is module-load-time policy and is copied into the expectation policy during init. NAT behavior is entirely delegated through the hook, so absence or failure of the NAT module changes behavior for NATed SNMP broadcasts.

## Test/Build Signals
Tests should cover module parameter timeout, helper registration/autoload alias, broadcast request and reply tracking, NAT hook invocation only under `IPS_NAT_MASK`, and unregister cleanup.
