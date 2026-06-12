# Research: sources/linux/net/bridge/br_input.c

## Purpose
`br_input.c` implements bridge ingress frame handling. It validates incoming Ethernet frames, handles reserved link-local addresses, invokes bridge netfilter prerouting, learns source addresses, applies VLAN/STP/MST/locked-port checks, performs FDB/MDB lookup, forwards or floods frames, and passes locally destined frames up the stack.

## Important APIs and Data Structures
- `br_handle_frame_finish()` is the main post-prerouting ingress decision function.
- `br_get_rx_handler()` returns the RX handler installed on bridge ports by `br_if.c`.
- `br_add_frame()` and `br_del_frame()` manage protocol-specific bridge frame handlers such as MRP.
- `br_pass_frame_up()` handles local delivery to the bridge netdevice through `NF_BR_LOCAL_IN`.
- `nf_hook_bridge_pre()` integrates `NF_BR_PRE_ROUTING`, including bridge netfilter broute behavior.
- Metadata is carried in `struct br_input_skb_cb` via `BR_INPUT_SKB_CB()`.

## Control Flow
- `br_handle_frame()` rejects loopback and invalid source MACs, ensures a writable skb, clears the bridge control block, handles VLAN tunnel metadata, and special-cases link-local Ethernet destinations.
- Registered frame-type handlers get a chance before normal forwarding; MRP uses this hook.
- Frames in forwarding or learning state enter `nf_hook_bridge_pre()` and then `br_handle_frame_finish()`.
- `br_handle_frame_finish()` validates the bridge port, resolves MST/STP state, applies VLAN ingress filtering, enforces locked-port/MAB source authorization, marks switchdev source state, learns the source MAC, classifies destination as unicast/multicast/broadcast, and handles neighbor suppression.
- For multicast, MDB lookup and querier/router logic decide whether to deliver locally, flood, or call `br_multicast_flood()`. For unicast, FDB lookup either passes local entries up, forwards to the learned port, or floods misses.
- If `local_rcv` is true, the skb is cloned before forwarding or passed up after forwarding.

## Dependencies
- Depends on FDB APIs (`br_fdb_find_rcu`, `br_fdb_update`), forwarding APIs (`br_forward`, `br_flood`, `br_multicast_flood`), VLAN helpers, multicast/MDB helpers, STP/MST state helpers, netfilter bridge hooks, DSA handling, ARP/ND suppression, and switchdev skb marking.
- Uses `br_port_get_rcu()` and RCU frame-type hlist traversal.

## Integration Points
- RX handlers installed by `br_if.c` enter this file for all software-bridged ports.
- `br_mrp.c` registers an `ETH_P_MRP` frame handler through `br_add_frame()`.
- `br_forward.c` owns egress delivery once this file has selected a destination or flooding mode.
- `br_fdb.c` supplies both source learning and destination lookup.
- `br_mdb.c` and multicast internals supply multicast destination decisions.

## Risks
- Link-local address handling mixes local delivery, optional forwarding masks, and STP expectations; changes can affect LLDP, pause frames, STP, and 802.1X behavior.
- Locked-port logic intentionally drops unknown, mismatched, and still-locked sources; relaxing it would affect MAB security.
- MST defers per-VLAN state filtering to VLAN ingress handling, while non-MST checks `p->state` directly.
- skb ownership varies across local receive, forwarding, flood, netfilter queue/drop/stolen verdicts, and broute paths.

## Test and Build Signals
- Test ingress with valid/invalid source MACs, link-local destinations, STP disabled/enabled states, MST enabled states, VLAN ingress filtering, locked/MAB ports, local bridge MAC destinations, unknown unicast flooding, multicast snooping, and ARP/ND suppression.
- Netfilter bridge builds should verify prerouting, broute, queue, drop, and local-in paths.
- DSA builds should verify `br_handle_frame_dummy()` is selected for DSA user ports.
