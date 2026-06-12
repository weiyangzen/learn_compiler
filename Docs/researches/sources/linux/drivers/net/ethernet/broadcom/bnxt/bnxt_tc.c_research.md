# Research: sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt_tc.c

## Purpose
`bnxt_tc.c` implements TC flower hardware offload for BNXT devices when `CONFIG_BNXT_FLOWER_OFFLOAD` is enabled. It parses flower matches/actions, validates hardware-supported patterns, programs CFA flows through HWRM, manages shared L2/tunnel reference state, supports VXLAN encap/decap offloads, handles indirect VXLAN block callbacks, and periodically updates delayed hardware stats.

## Important APIs and Data Structures
- Public entry points are `bnxt_init_tc()`, `bnxt_shutdown_tc()`, `bnxt_tc_setup_flower()`, and `bnxt_tc_flow_stats_work()`.
- Core flow data comes from `struct bnxt_tc_flow`, `struct bnxt_tc_actions`, `struct bnxt_tc_flow_node`, `struct bnxt_tc_l2_node`, and `struct bnxt_tc_tunnel_node` from `bnxt_tc.h`.
- `bp->tc_info` owns rhashtables for flow cookies, shared L2 keys, decap L2 keys, decap tunnel nodes, and encap tunnel nodes, plus stats batch state and a mutex.
- Firmware programming uses HWRM CFA commands including `HWRM_CFA_FLOW_ALLOC`, `HWRM_CFA_FLOW_FREE`, `HWRM_CFA_DECAP_FILTER_ALLOC/FREE`, `HWRM_CFA_ENCAP_RECORD_ALLOC/FREE`, and `HWRM_CFA_FLOW_STATS`.

## Control Flow
- `bnxt_init_tc()` checks HWRM spec support, allocates `tc_info`, initializes rhashtables, enables `NETIF_F_HW_TC`, initializes indirect block state, and registers `flow_indr_dev_register()` for VXLAN netdevices.
- `bnxt_tc_setup_flower()` dispatches `FLOW_CLS_REPLACE`, `FLOW_CLS_DESTROY`, and `FLOW_CLS_STATS` to add, delete, and stats paths.
- Add flow path: allocate a node, parse keys/actions, set source FID and direction, run `bnxt_tc_can_offload()`, replace any existing same-cookie flow, acquire the TC mutex, acquire shared L2 and tunnel handles, allocate the CFA flow, then insert the node into the flow rhashtable.
- Delete path frees the hardware flow, releases tunnel and L2 references under the TC mutex, removes the cookie from the flow rhashtable, and RCU-frees the node.
- Tunnel paths cache encap/decap handles by `ip_tunnel_key`; new handles resolve route/neighbour L2 information before issuing HWRM allocation.
- Stats work walks the flow rhashtable in batches, asks firmware for counters, accumulates wraparound-aware 36-bit byte and 28-bit packet values, and reports deltas on later `FLOW_CLS_STATS`.

## Dependencies
- Depends on Linux TC flower/action APIs, flow dissector helpers, rhashtable, VXLAN and tunnel metadata helpers, route and neighbour lookup under `CONFIG_INET`, VLAN helpers, and BNXT HWRM infrastructure.
- Integrates with SR-IOV/VF representor code through `bnxt_vfr.h` and `bnxt_sriov.h` to translate destination netdevices into PF/VF FIDs.
- Hardware support is gated by firmware spec `>= 0x10803` and capabilities such as `BNXT_FW_CAP_OVS_64BIT_HANDLE`.

## Integration Points
- PF and VF-representor `ndo_setup_tc` callbacks call `bnxt_tc_setup_flower()` with the correct source FID.
- Indirect VXLAN devices are registered through `flow_indr_dev_register()` so tunnel netdev ingress flower rules can be offloaded through the PF.
- Route/neighbour resolution for tunnel encap/decap uses the PF netdev and optionally VLAN upper devices to populate hardware L2 rewrite/decap records.
- BNXT periodic service work can call `bnxt_tc_flow_stats_work()` to refresh delayed hardware stats.

## Risks
- Supported match/action combinations are narrow: no encapsulated IPv6 address match, only IPv4 tunnel encap, limited VLAN masks, exact MAC masks, required ethertype, and TCP/UDP requirement when matching ports.
- Shared L2 and tunnel refcounting crosses firmware objects and rhashtable nodes. Error unwinding around `bnxt_tc_add_flow()` must release handles in reverse order or leaks/stale references can result.
- Tunnel header resolution depends on current route and neighbour state; missing neighbour entries or routes reject offload.
- Counter wraparound handling assumes firmware-programmed counter widths of 36 and 28 bits.
- The file uses RCU freeing with rhashtable lookups and a separate mutex for L2/tunnel critical sections; concurrency changes need care.

## Test and Build Signals
- Build requires `CONFIG_BNXT_FLOWER_OFFLOAD`; the header provides stubs otherwise.
- Compile checks should cover `CONFIG_INET` and non-`CONFIG_INET` tunnel resolution branches.
- Runtime signals include adding/removing/replacing flower rules for drop, redirect, VLAN push/pop, pedit L2/NAT, VXLAN encap/decap, PF-to-VF representor forwarding, indirect VXLAN offload, and stats queries.
- Negative tests should cover unsupported masks/actions and route/neighbour absence to confirm `-EOPNOTSUPP` or `-EINVAL` paths.
