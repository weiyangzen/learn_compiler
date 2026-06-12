# Research: sources/linux/net/sched/act_mirred.c

## Purpose
`act_mirred.c` implements the tc mirror/redirect action. It can clone or redirect packets to another netdevice or broadcast them across the ports of a tc block, with support for egress and ingress injection.

## Important APIs/Data Structures
The action is registered through `act_mirred_ops` as kind `mirred` and ID `TCA_ID_MIRRED`. Per-action state is `struct tcf_mirred`, including `tcfm_dev`, `tcfm_blockid`, `tcfm_eaction`, `tcfm_mac_header_xmit`, and a global `tcfm_list` node used for device unregister handling.

Important helpers include `tcf_mirred_is_act_redirect()`, `tcf_mirred_act_wants_ingress()`, `tcf_mirred_to_dev()`, `tcf_mirred_forward()`, `tcf_blockcast()`, and `tcf_mirred_offload_act_setup()`. Device references use `netdev_tracker_alloc()`, `netdev_put()`, RCU pointer replacement, and a netdevice notifier.

## Control Flow
Initialization parses `TCA_MIRRED_PARMS` and optional `TCA_MIRRED_BLOCKID`, allocates or replaces a tc action through the IDR API, validates `eaction`, resolves either a target device or block ID, validates the control action, and publishes state under `tcf_lock`. New actions are added to `mirred_list`.

At runtime, `tcf_mirred_act()` updates stats, enforces the mirred recursion limit, chooses block broadcast or single-device forwarding, and reads action state under RCU. `tcf_mirred_to_dev()` verifies carrier state, detects direct loops, decides whether to clone, adjusts MAC/network header position for ingress versus egress expectations, resets connection tracking, assigns `skb_iif` and `dev`, and injects through `tcf_dev_queue_xmit()`, `netif_rx()`, or `netif_receive_skb()`.

## Dependencies
This file depends on the tc action core, netdevice lifetime APIs, RCU, per-network action registration, packet classifier offload structures, dst handling, and device transmit/receive paths. It also uses a per-CPU or current-task `netdev_xmit` nesting tracker depending on `CONFIG_PREEMPT_RT`.

## Integration Points
Netlink users configure mirroring or redirection through `tc_mirred` attributes. Hardware offload maps mirred modes to `FLOW_ACTION_REDIRECT`, `FLOW_ACTION_MIRRED`, `FLOW_ACTION_REDIRECT_INGRESS`, or `FLOW_ACTION_MIRRED_INGRESS`. Block mode integrates with `tcf_block_lookup()` and `block->ports`. The netdevice notifier clears stale device pointers on `NETDEV_UNREGISTER`.

## Risks
Header positioning is subtle because ingress and egress paths expect different skb data pointers, and target devices may or may not transmit with the MAC header. Redirect without cloning consumes the original skb only when reinsertion is valid. Loop and recursion checks reduce but do not simplify all forwarding topologies. Device unregister handling must preserve RCU safety and reference tracking. Block redirect uses mirror actions for all but the final port, so ordering affects which target receives the redirected packet.

## Test/Build Signals
Build signals include `act_mirred` module compilation, pernet registration, and netdevice notifier registration. Runtime tests should cover egress mirror, egress redirect, ingress mirror, ingress redirect, down-device behavior, same-device loop rejection, block broadcast, device unregister, and offload conversion. Packet tests need to assert skb consumption/drop behavior and stats for overlimit and drops.
