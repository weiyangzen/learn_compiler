# Research: sources/linux/include/linux/netfilter/nf_conntrack_snmp.h

## Purpose
Declares the SNMP NAT hook used by conntrack/NAT support to adjust SNMP packets.

## Important APIs/Data Structures
`nf_nat_snmp_hook_fn` is the callback signature taking an skb, protocol offset, conntrack, and conntrack info. `nf_nat_snmp_hook` is the RCU-protected global hook pointer.

## Control Flow
SNMP conntrack/NAT code checks the hook pointer and calls it when a packet requires NAT-aware SNMP payload handling. This header does not implement parsing or mutation.

## Dependencies
Includes netfilter and skb types and relies on conntrack type declarations from included netfilter context.

## Integration Points
Connects protocol helper code to an optional NAT module without a direct link-time dependency.

## Risks
The hook mutates packet data, so callers must ensure writable skb data and correct protocol offsets. RCU lifetime must be respected when dereferencing `nf_nat_snmp_hook`.

## Test/Build Signals
Build coverage comes from SNMP NAT/helper configurations. Runtime signals include successful SNMP traffic through NAT and clean behavior when the NAT hook module is absent.
