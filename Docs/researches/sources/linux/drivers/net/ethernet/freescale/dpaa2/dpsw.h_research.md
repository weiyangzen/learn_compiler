# Research: sources/linux/drivers/net/ethernet/freescale/dpaa2/dpsw.h

## Purpose
This header is the public DPAA2 Data Path Switch control API. It describes switch object options, event masks, interface/link/VLAN/FDB/ACL/control-interface configuration structures, enums, and function prototypes implemented by `dpsw.c`.

## Important APIs/data structures
Core constants include `DPSW_MAX_PRIORITIES`, `DPSW_MAX_IF`, IRQ indices, IRQ event masks, switch option masks, and link option masks. `struct dpsw_attr` reports object capacity and current state. `struct dpsw_link_cfg` and `struct dpsw_link_state` configure or report link rate, options, and link up state.

Interface and bridge structures include `struct dpsw_tci_cfg`, `struct dpsw_stp_cfg`, `struct dpsw_if_attr`, `struct dpsw_vlan_cfg`, `struct dpsw_vlan_if_cfg`, `struct dpsw_fdb_cfg`, unicast/multicast FDB entry configs, `struct fdb_dump_entry`, `struct dpsw_egress_flood_cfg`, and learning mode enums. Control-plane structures include `struct dpsw_ctrl_if_attr`, `struct dpsw_ctrl_if_pools_cfg`, `struct dpsw_ctrl_if_queue_cfg`, and destination configuration. ACL structures include `struct dpsw_acl_fields`, `struct dpsw_acl_key`, `struct dpsw_acl_result`, and `struct dpsw_acl_entry_cfg`.

## Control flow
The header implies a session flow: open a DPSW object, enable or configure it, operate on interfaces, VLANs, FDBs, ACLs, control queues, learning and flooding state, then close it. ACL entry flow is two-step: fill a `struct dpsw_acl_key`, call `dpsw_acl_prepare_entry_cfg()` into a DMA buffer, then pass the resulting IOVA in `struct dpsw_acl_entry_cfg` to add or remove a rule.

## Dependencies
The header forward-declares `struct fsl_mc_io` and uses kernel integer typedefs. The implementation uses `dpsw-cmd.h` for command layouts. The structures are designed around MC firmware capabilities rather than Linux bridge objects directly.

## Integration points
Driver code includes this file to manage DPAA2 switch objects without directly depending on packed command ABI details. VLAN, FDB, flooding, and ACL APIs are natural integration points for switchdev, bridge, or DPAA2 management layers.

## Risks
The header exposes raw firmware-oriented concepts. `DPSW_STP_STATE_DISABLED` and `DPSW_STP_STATE_BLOCKING` are both defined as zero, which consumers must understand as the device ABI rather than distinct C values. The enum name `DPSW_FDB_ENTRY_DINAMIC` is misspelled but forms part of the source API. Large interface arrays depend on `DPSW_MAX_IF` and are converted to a bitmap by implementation code, so caller ordering is not meaningful.

## Test/build signals
Build signals are include compatibility and prototype linkage with `dpsw.c`. Runtime signals include successful object open, API version query, attribute decoding, interface attribute reads, VLAN/FDB mutations, ACL rule programming, and control interface setup on DPAA2 hardware or MC simulation.
