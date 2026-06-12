# Research: sources/linux/drivers/net/ethernet/netronome/nfp/flower/action.c

## Purpose
`flower/action.c` compiles Linux TC flower actions into NFP Flower firmware action blocks. It translates VLAN, MPLS, mirred/redirect, tunnel encapsulation, pedit/mangle, checksum, packet type, and police actions into the compact action list carried in `struct nfp_fl_payload`.

## Important APIs/data structures
The public entry point is `nfp_flower_compile_action()`. It consumes a `flow_rule`, ingress `net_device`, target `nfp_fl_payload`, and optional extack, then fills `nfp_flow->action_data`, `nfp_flow->meta.act_len`, and `nfp_flow->meta.shortcut`.

Firmware action structures and opcodes are defined in `cmsg.h`: `nfp_fl_output`, `nfp_fl_push_vlan`, `nfp_fl_pop_vlan`, `nfp_fl_pre_lag`, `nfp_fl_pre_tunnel`, `nfp_fl_set_tun`, `nfp_fl_push_geneve`, MPLS actions, pedit set actions, and meter actions. `struct nfp_flower_pedit_acts` temporarily accumulates mangle actions before they are emitted in firmware order.

## Control flow
`nfp_flower_compile_action()` first checks delayed hardware stats support, clears the action buffer, then iterates over `flow_action` entries. Consecutive mangle actions are bracketed by `nfp_fl_check_mangle_start()` and `nfp_fl_check_mangle_end()`: each pedit updates `set_act`, then `nfp_fl_commit_mangle()` emits the required set actions and records which checksums hardware will fix.

`nfp_flower_loop_action()` dispatches each action. Drops set the shortcut to drop. Redirect/mirred actions call `nfp_flower_output_action()`, which validates representor, LAG, internal pre-tunnel, or tunnel output and may prepend a LAG pre-action. VLAN/MPLS actions append fixed firmware blocks. Tunnel encap prepends a pre-tunnel action, optionally emits Geneve option actions in reverse order, and emits `SET_TUNNEL`. Tunnel decap is accepted as already handled. Police actions require meter firmware support and an existing meter entry.

Checksum actions are treated as validation: if the requested checksum recalculation is not already covered by hardware side effects from pedit actions, offload is rejected. After more than one action, the shortcut is forced to null because shortcut optimization applies only to simple action lists.

## Dependencies
The compiler depends on TC action APIs, tunnel metadata helpers, routing lookups for default tunnel TTL, NFP representor helpers, Flower LAG helpers, meter lookup, firmware feature flags, and action layout constants from `cmsg.h`.

## Integration points
Flow offload paths call this when constructing or merging Flower payloads. Conntrack merge code reuses it by constructing a synthetic combined `flow_rule`. LAG integration uses `nfp_flower_lag_populate_pre_action()` and `nfp_flower_lag_get_output_id()`. Tunnel output depends on firmware tunnel-neighbor infrastructure and pre-tunnel rule support.

## Risks
Action-list size is capped at `NFP_FL_MAX_A_SIZ`; every append/prepend path must maintain the length checks. Prepending pre-LAG and pre-tunnel actions uses `memmove()`, so ordering bugs can corrupt existing actions. Pedit masks must be firmware-compatible and must not set bits outside their masks. Tunnel flag constants are deliberately checked against kernel values because firmware ABI uses fixed values. The helper `nfp_fl_check_mangle_end()` compares `current_act_idx == flow_act->num_entries`, which is one past the last valid index; care is needed if this logic is modified.

## Test/build signals
Build coverage needs TC action, tunnel, MPLS, and Flower support. Functional signals are extack messages for unsupported actions, invalid pedit offsets/masks, oversized action lists, unsupported tunnel flags/options, missing LAG groups, meter lookup failures, and successful offload payloads for representative VLAN/MPLS/tunnel/pedit/output combinations.
