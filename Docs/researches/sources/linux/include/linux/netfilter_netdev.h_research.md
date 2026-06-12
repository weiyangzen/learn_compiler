# Research: sources/linux/include/linux/netfilter_netdev.h

## Purpose
Defines inline helpers for netdev ingress and egress netfilter hook integration.

## Important APIs/Data Structures
`nf_hook_ingress_active()` checks ingress hook availability, optionally using static keys. `nf_hook_ingress()` initializes netdev ingress hook state and calls `nf_hook_slow()`. `nf_hook_egress_active()` and `nf_hook_egress()` do the same for egress and return the skb or consume/drop it with an xmit return code. `nf_skip_egress()` manages the skb skip flag when configured. `nf_hook_netdev_init()` initializes per-device hook pointers.

## Control Flow
Ingress callers first check active hooks, then invoke netfilter under RCU. Egress callers classify before transmission unless `nf_skip_egress` is set; a netfilter verdict of accept returns the original skb, drop/error consumes it and sets `rc`.

## Dependencies
Depends on netfilter core, netdevice fields for ingress/egress hook entries, RCU, static keys, and skb flags.

## Integration Points
Used by network device receive/transmit paths to layer netfilter with traffic control. The comments define ordering: ingress tc before netfilter, egress netfilter before tc unless skip state applies.

## Risks
Callers must hold the required RCU lock. The ingress path returns `-1` for consumed packets when `nf_hook_slow()` returns 0, which differs from normal success conventions. Egress skip handling is important for recursive tunnel and tc redirect paths.

## Test/Build Signals
Build with ingress, egress, jump-label, and skip-egress config combinations. Runtime tests should cover hook absence, accept/drop/consume verdicts, tc redirect ordering, tunnel recursion, and per-device hook initialization.
