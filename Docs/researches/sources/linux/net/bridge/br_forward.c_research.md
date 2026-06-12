# Research: sources/linux/net/bridge/br_forward.c

## Purpose
`br_forward.c` implements bridge egress forwarding and flooding. It decides whether an skb may be delivered to a port, handles VLAN egress transformation, invokes bridge netfilter hooks, queues packets to devices, and performs unicast, unknown-unicast, broadcast, and multicast fanout.

## Important APIs and Data Structures
- `br_forward()` forwards one skb to a selected `struct net_bridge_port`.
- `br_flood()` floods unicast, multicast, or broadcast traffic across eligible ports.
- `br_multicast_flood()` is compiled with IGMP snooping and floods through MDB port groups plus multicast router ports.
- `br_forward_finish()` and `br_dev_queue_push_xmit()` form the post-routing transmit path.
- `should_deliver()` centralizes egress gating: hairpin/origin-port checks, STP/MST forwarding state, VLAN egress admission, switchdev egress policy, and isolated-port checks.

## Control Flow
- Directed forwarding first handles optional backup-port redirection if the original destination link is not running or lacks carrier.
- If `should_deliver()` passes, `br_forward()` either sends the skb directly to `__br_forward()` or clones it when the frame is also needed locally.
- `__br_forward()` marks switchdev forwarding state, applies `br_handle_vlan()`, changes `skb->dev` to the egress port, runs `NF_BR_FORWARD` or `NF_BR_LOCAL_OUT`, and finishes via `br_forward_finish()`.
- Flooding iterates `br->port_list` under RCU, applies flood flags (`BR_FLOOD`, `BR_MCAST_FLOOD`, `BR_BCAST_FLOOD`) and proxy ARP suppression rules, and uses a "previous port" clone strategy so only the final recipient receives the original skb.
- Multicast flooding merges MDB port-group and router-port streams, handles multicast-to-unicast copies, group mode filtering, blocked entries, and local receive cloning.

## Dependencies
- Depends on bridge VLAN helpers (`br_allowed_egress`, `br_handle_vlan`), MST/STP state (`br_mst_is_enabled`, `p->state`), switchdev skb markings, multicast helpers, and bridge netfilter hooks.
- Uses skb cloning/copying, `dev_queue_xmit()`, netpoll transmit, checksum helpers, and skb drop reasons.
- Reads `BR_INPUT_SKB_CB()` metadata populated by ingress code, including bridge device, isolation, proxy ARP, backup nexthop, and multicast state.

## Integration Points
- Called by `br_input.c` after FDB/MDB lookup and by `br_mrp.c` for MRP frame forwarding.
- Uses FDB-selected destination ports but does not perform FDB lookup itself.
- Exposes `br_forward_finish()` and `br_dev_queue_push_xmit()` for bridge netfilter continuation.
- Updates multicast transmit counters used by bridge multicast accounting.

## Risks
- The clone-on-previous-port strategy is subtle: ownership of the original skb changes depending on `local_rcv` and the final eligible port.
- `should_deliver()` combines several independent policy layers; missing one can leak frames across VLANs, isolated ports, blocked STP/MST states, or switchdev domains.
- Backup-port redirection mutates skb bridge control-block metadata and can surprise later egress logic.
- Multicast-to-unicast rewrites destination MACs on copied skbs; incorrect copying would corrupt the shared skb.

## Test and Build Signals
- Exercise known unicast, unknown unicast, broadcast, multicast with and without IGMP snooping, hairpin mode, isolated ports, VLAN egress filtering, and blocked STP/MST ports.
- Netfilter-enabled builds should verify `NF_BR_FORWARD`, `NF_BR_LOCAL_OUT`, and `NF_BR_POST_ROUTING` traversal.
- Switchdev builds should verify offload forwarding marks and hardware-domain egress decisions.
