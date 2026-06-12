# Research: sources/linux/drivers/net/ethernet/netronome/nfp/flower/main.h

## Purpose
This header is the shared internal contract for the Netronome NFP Flower app. It centralizes feature bits, metadata allocation state, flow payload state, tunnel/offload bookkeeping, QoS and meter state, and function prototypes used by Flower match compilation, offload control, tunnel configuration, LAG, QoS, and conntrack support.

## Important APIs/Data Structures
- Feature flags such as `NFP_FL_FEATS_*`, `NFP_FL_ENABLE_FLOW_MERGE`, and `NFP_FL_ENABLE_LAG` describe firmware capabilities and enabled host behavior.
- `struct nfp_flower_priv` is the main per-app private state. It holds flow, stats, mask, merge, conntrack, neighbour, meter, tunnel, LAG, workqueue, and synchronization objects.
- `struct nfp_fl_payload` is the compiled TC flower rule representation: metadata, cookie, ingress device, key/mask/action buffers, tunnel endpoint references, hardware state, merge links, and pre-tunnel rule metadata.
- `struct nfp_fl_rule_metadata`, `struct nfp_fl_key_ls`, `struct nfp_fl_stats`, `struct nfp_fl_payload_link`, and `struct nfp_merge_info` define the compiled flow format and merge tracking.
- Tunnel and pre-tunnel structures include `nfp_fl_tunnel_offloads`, `nfp_tun_neigh_v4`, `nfp_tun_neigh_v6`, `nfp_neigh_entry`, and `nfp_predt_entry`.
- QoS/meter structures include `nfp_fl_qos`, `nfp_meter_entry`, `nfp_meter_stats_entry`, and `enum nfp_meter_op`.
- Inline helpers gate internal-port offload and identify merge flows or supported bridges.

## Control Flow
There is no executable control flow in this header, but it defines the call graph boundaries for Flower:
- TC setup enters through `nfp_flower_setup_tc()` or indirect setup callbacks.
- Flow installation flows through key-layer calculation, match compilation, action compilation, metadata allocation, and firmware transmit helpers declared here.
- Flow deletion and stats use the payload lookup and metadata update helpers.
- Tunnel setup/teardown, neighbour updates, pre-tunnel messages, QoS setup, meter action offload, and LAG helpers are exposed to other Flower compilation units.

## Dependencies
- Includes Flower control-message definitions from `cmsg.h` and base NFP net definitions from `../nfp_net.h`.
- Depends on kernel hashtable/rhashtable, circ_buf, IDR/IDA, workqueue, time, flow offload, pkt_cls, pkt_sched, and TCP definitions.
- References types from nearby NFP app/repr/port code and Flower conntrack through forward declarations and prototypes.

## Integration Points
- Used by `match.c`, `metadata.c`, `offload.c`, `qos_conf.c`, `tunnel_conf.c`, and other Flower files as the common ABI for in-driver state.
- Connects Linux TC flower/matchall/action APIs to NFP firmware control messages through shared payload and metadata layouts.
- The prototypes in this header are the integration surface between independent Flower subsystems: match/action compilation, metadata allocation, tunnel neighbour management, QoS, LAG, and conntrack.

## Risks
- `struct nfp_flower_priv` is broad shared state; lock ownership must match the documented fields (`stats_lock`, `qos_stats_lock`, `meter_stats_lock`, `predt_lock`, `nfp_fl_lock`) or cross-subsystem races are likely.
- Firmware feature bits gate wire-format behavior, so adding fields without capability checks can desynchronize host and firmware.
- `nfp_fl_payload` owns dynamically allocated key, mask, and action buffers; callers must pair allocation, metadata release, tunnel reference release, table removal, and RCU freeing correctly.
- Several IDs use circular buffers or IDA/rhashtable lifetimes. Exhaustion or premature reuse can lead to firmware-visible collisions.

## Test/Build Signals
- Build signals include successful compilation of all Flower objects that include this header and correct prototype compatibility.
- Runtime signals come from successful TC flower add/delete/stats operations, tunnel endpoint programming, QoS rate limiter configuration, meter action offload, and flow-merge behavior.
- Warning signals include rhashtable cleanup warnings, failed mask/stats ID allocation, firmware cmsg warnings, and extack errors from TC offload paths.
