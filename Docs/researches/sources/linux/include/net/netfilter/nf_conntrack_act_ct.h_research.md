# Research: sources/linux/include/net/netfilter/nf_conntrack_act_ct.h

## Purpose
This header defines the conntrack extension used by the traffic-control `ct` action.

## Important APIs and Data Structures
`struct nf_conn_act_ct_ext` carries a `net_device *` for action-specific state. Helpers find the extension, fill it from an skb and conntrack, and add it when needed.

## Control Flow
The tc ct action attaches extension state to conntracks so later packet processing can recover the device context associated with the action.

## Dependencies
It depends on conntrack extensions, sk_buffs, netdevices, and the act_ct integration code.

## Integration Points
It integrates TC actions with netfilter conntrack state shared across packets.

## Risks
The extension may be missing, so users must handle `NULL`. Stored device pointers need correct lifetime assumptions relative to conntrack lifetime.

## Test and Build Signals
Build signals are TC ct and conntrack extension builds. Runtime signals include act_ct flows carrying expected device context and no stale netdev pointer use.
