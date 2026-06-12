# Research: sources/linux/drivers/net/ethernet/freescale/dpaa2/dpaa2-switch.h

## Purpose
`dpaa2-switch.h` defines the private ABI shared by the DPAA2 switch driver implementation and its TC/classifier companion code. It centralizes switch constants, CPU datapath sizing, per-port/per-switch state, ACL/mirror/filter bookkeeping, and exported helper prototypes.

## Important APIs and Data Structures
- Constants describe IRQ count, VLAN state bits, maximum frame length, RX buffer/store sizing, portal retry count, TX annotation/headroom requirements, and ACL capacity.
- `struct dpaa2_switch_fq` tracks one hardware frame queue, its DPIO store, notification context, NAPI instance, and queue ID.
- `struct dpaa2_switch_fdb` binds a DPSW FDB ID to an optional bridge netdevice and local in-use state.
- `struct dpaa2_switch_acl_entry` and `struct dpaa2_switch_mirror_entry` are list nodes for TC offloaded ACL and mirror rules.
- `struct dpaa2_switch_filter_block` owns one DPSW ACL table, a port bitmap, ACL rule list/count, and mirror list.
- `struct ethsw_port_priv` is per-netdev private state: port ID, VLAN bitmap/PVID, TX qdid, FDB pointer, flood/learning flags, filter block, DPMAC pointer, and MAC lock.
- `struct ethsw_core` is device-global state: MC portal/handle/attributes, feature bits, port array, IOMMU domain, VLAN bitmap, workqueue, FQs, DPBP state, FDB/filter arrays, and mirror port.
- Public helpers include device checking, VLAN add/delete wrappers, FDB callback type, and TC/ACL/mirror offload entry points implemented outside this header.

## Control Flow
- The header itself has no runtime control flow, but its inline helpers participate in driver decisions.
- `dpaa2_switch_get_index()` scans the switch port array to map a netdevice back to a switch interface index.
- `dpaa2_switch_supports_cpu_traffic()` validates DPSW attributes needed by `dpaa2-switch.c` before probe continues.
- `dpaa2_switch_port_is_type_phy()` and `dpaa2_switch_port_has_mac()` abstract DPMAC presence/type checks for open/stop/link handling.
- `dpaa2_switch_acl_tbl_is_full()` protects classifier code from exceeding hardware ACL capacity after reserving the default trap entry.

## Dependencies
- Kernel networking headers for netdevice, etherdevice, RTNL, VLAN, bridge flags, and switchdev objects.
- TC classifier declarations from `net/pkt_cls.h`.
- FSL MC and DPAA2 I/O definitions from `linux/fsl/mc.h` and `soc/fsl/dpaa2-io.h`.
- Local `dpaa2-mac.h` for DPMAC/PHY helpers and `dpsw.h` for DPSW command and data structures.

## Integration Points
- Included by `dpaa2-switch.c` and TC offload support files that implement flower, matchall, ACL, and mirroring functions.
- Structures are embedded in Linux `net_device` private storage and MC/DPIO callbacks, so field layout must remain compatible with the corresponding C code.
- VLAN state bits bridge Linux bridge/VLAN semantics to DPSW VLAN membership, untagged egress, PVID, and global switch VLAN state.
- Filter block structures connect Linux `flow_block_cb` sharing with hardware ACL table sharing across switch ports.

## Risks
- VLAN state arrays are sized for all 4096 possible VLAN IDs in both core and per-port state; code must index only valid VIDs.
- `dpaa2_switch_get_index()` assumes `ethsw->ports[i]` is populated before dereference; callers must avoid partially initialized arrays.
- `dpaa2_switch_port_is_type_phy()` dereferences `port_priv->mac` through `dpaa2_mac_is_type_phy()`, so callers must account for absent MACs unless the helper tolerates NULL.
- ACL capacity reserves `DPAA2_ETHSW_PORT_DEFAULT_TRAPS`; TC code must keep `num_acl_rules` synchronized with actual hardware rules.

## Test/Build Signals
- Compile coverage requires all declarations to match the implementation files and local DPSW/DPMAC/TC helper prototypes.
- Runtime validation comes indirectly through switch probe, TC flower/matchall offload, bridge VLAN operations, and MAC endpoint attach/detach.
- Static analysis should check nullability of `ethsw->ports[]` and `port_priv->mac` around inline helper use.
