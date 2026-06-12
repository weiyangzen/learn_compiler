# Research: sources/linux/drivers/net/ethernet/netronome/nfp/flower/offload.c

## Purpose
This file is the main TC Flower offload engine for the NFP Flower app. It validates supported match keys, calculates firmware key layers, allocates and transmits flow payloads, handles add/delete/stats commands, manages flow merging, validates pre-tunnel rules, and registers direct and indirect TC block callbacks.

## Important APIs/Data Structures
- `nfp_flower_xmit_flow()` serializes `nfp_fl_payload` metadata, key, mask, and action data into Flower control messages.
- `nfp_flower_calculate_key_layers()` validates dissector keys and computes `struct nfp_fl_key_ls`.
- `nfp_flower_allocate_new()` allocates a flow payload and its key/mask/action buffers.
- `nfp_flower_merge_offloaded_flows()`, `nfp_flower_del_linked_merge_flows()`, and helper structures such as `nfp_flower_merge_check` implement flow-merge handling.
- Add/delete/stats operations are implemented through `nfp_flower_add_offload()`, `nfp_flower_del_offload()`, and `nfp_flower_get_stats()`.
- TC integration is exposed by `nfp_flower_setup_tc()` and `nfp_flower_indr_setup_tc_cb()`.

## Control Flow
- Add flow: pre-check conntrack and chain constraints, calculate key layers, allocate payload, compile match and actions, optionally validate pre-tunnel rules, allocate metadata, insert into the flow table, send either pre-tunnel or normal add control message, and mark `in_hw`.
- Delete flow: check conntrack map first, find the payload by cookie/netdev, release metadata, release tunnel endpoint references, delete pre-tunnel or normal firmware state when needed, remove linked merge flows, decrement representor offload count, remove from table, and RCU-free the payload.
- Stats flow: find conntrack or normal payload, distribute merge-flow stats into subflows if needed, report and reset counters through `flow_stats_update()`.
- Merge flow: verify two subflows can be merged, construct a merged payload from subflow 1's match and combined actions, link merge/subflow relationships, allocate metadata, insert flow and merge records, transmit a flow modification, and mark the first subflow as no longer in hardware.
- TC block setup binds Flower and matchall handlers to representor ingress blocks and supports indirect blocks for eligible non-representor/internal devices.

## Dependencies
- Includes Linux skb, devlink, pkt_cls, and Flower/NFP headers.
- Depends on match compilation from `match.c`, action compilation from `action.c`, metadata management from `metadata.c`, QoS from `qos_conf.c`, tunnel/pre-tunnel helpers from `tunnel_conf.c`, LAG helpers, conntrack helpers, and NFP app/port/repr APIs.
- Uses TC flow dissector keys, flow block callbacks, netlink extack, rhashtable, RCU freeing, and NFP control transmit.

## Integration Points
- This is the central bridge from Linux TC callbacks to firmware control messages.
- It coordinates with `metadata.c` for stats/mask IDs, `match.c` for keys, `action.c` for action payloads, and `tunnel_conf.c` for tunnel endpoints and pre-tunnel neighbour linkage.
- It exposes matchall QoS offload via `nfp_flower_setup_qos_offload()` and action offload through indirect no-device setup.
- Conntrack offloads are routed to `conntrack.c` before normal flow handling.

## Risks
- Key-layer validation and match compilation must stay synchronized; unsupported dissector combinations are explicitly rejected to avoid firmware misparse.
- Many add paths allocate multiple resources before firmware transmit. Error unwinds must free payload buffers, release metadata, remove table entries, and undo tunnel references.
- Flow merge logic depends on action ordering and mask coverage. Incorrect merge acceptance can change packet semantics after recirculation.
- Pre-tunnel rules have strict match/action constraints and feature-dependent behavior for `NFP_FL_FEATS_DECAP_V2`.
- The file relies on `nfp_fl_lock` around TC operations; bypassing it can race flow tables, stats, and firmware version updates.

## Test/Build Signals
- TC Flower add/delete/stats on representor ingress is the main runtime signal.
- Negative tests should cover unsupported dissectors, tunnel key requirements, VLAN/Geneve/IPv6-tunnel feature gating, ARP rejection, TCP flag constraints, and chain-index rejection.
- Merge behavior is signaled by successful firmware flow modifications and distributed stats on subflows.
- Indirect block tests should exercise supported non-representor devices and internal-port egress/ingress binder selection.
