# Research: sources/linux/drivers/net/team/team_mode_broadcast.c

## Purpose
`team_mode_broadcast.c` implements the team broadcast mode. It transmits each outgoing packet on every TX-capable port, using skb clones for all but the final port, and relies on core helpers to set each port to the team's device address.

## Important APIs/data structures
The main function is `bc_transmit()`. The mode is described by `bc_mode_ops` and `bc_mode`, with `.kind = "broadcast"` and `.lag_tx_type = NETDEV_LAG_TX_TYPE_BROADCAST`.

The mode uses team core helpers `team_port_txable()`, `team_dev_queue_xmit()`, `team_modeop_port_enter()`, and `team_modeop_port_change_dev_addr()`.

## Control flow
Module init registers the mode with the team core. On transmit, `bc_transmit()` iterates the team port list under RCU, tracks the latest TX-capable port, clones the skb for each previously selected port, and sends each clone through that previous port. After the loop, it sends the original skb through the last TX-capable port.

The function returns true if at least one queued transmission succeeds. If no port is TX-capable, no clone or final send occurs and the original skb is not consumed in the loop.

## Dependencies
This mode depends on the team core port list and transmit helpers, RCU list iteration, skb cloning with `GFP_ATOMIC`, netdevice LAG type constants, and module registration infrastructure.

## Integration points
The module is selected as `broadcast` through the team mode API and advertises `MODULE_ALIAS_TEAM_MODE("broadcast")`. Port entry and address-change callbacks reuse core mode operations so added ports receive the team MAC address.

## Risks
Broadcast transmit depends on successful skb cloning for all but the last port. Clone allocation failures can reduce fanout without failing the whole transmit if a later send succeeds. The original skb must be consumed exactly once on the final selected port; changes to loop ordering can create leaks or double frees.

Large fanout can amplify traffic and stress lower devices. The mode also assumes the team core supplies RCU protection and correct TX-capable filtering.

## Test/build signals
Build signals are successful compilation of `team_mode_broadcast` and exported helper resolution. Runtime tests should verify one egress packet per TX-enabled port, behavior when ports are disabled, clone allocation failure handling if fault injection is available, MAC address propagation to ports, and correct behavior when the last port changes or all ports are removed.
