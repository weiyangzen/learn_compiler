# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/nic/otx2_common.h

## Purpose

`otx2_common.h` is the shared contract for the OcteonTX2/CN10K/CN20K RVU NIC driver code in this subset. It centralizes device IDs, hardware capability flags, queue and statistics state, mailbox wrappers, register access helpers, feature-specific state structures, and cross-file function declarations used by PF, devlink, ethtool, flow, PTP, DMAC filter, and DCB/PFC code.

## Important APIs and Data Structures

`struct otx2_nic` is the primary per-device object. It binds the `net_device`, PCI device, MMIO base, mailbox state, queue set, hardware configuration, flow configuration, PTP state, devlink handle, QoS/PFC state, SR-IOV VF configuration, representor state, MACsec/IPsec state, and AF_XDP state.

`struct otx2_hw` carries queue counts, NPA/NIX resource sizing, scheduler queues, coalescing parameters, segmentation indexes, RSS configuration, MSI-X offsets, CGX/RPM stats, link counts, LMTST state, and capability bits such as `CN10K_MBOX`, `CN10K_LMTST`, `CN10K_RPM`, `CN10K_PTP_ONESTEP`, and `QOS_CIR_PIR_SUPPORT`.

`struct mbox` wraps down and up `otx2_mbox` channels with work items, a bounce buffer, owner `otx2_nic`, and a mutex used by nearly every mailbox-backed control path.

`struct otx2_flow_config` tracks MCAM entries, default entries, active flow count, DMAC filter bitmap/index mapping, flow lists, ntuple support, mark-flow refcounting, VLAN offsets, and configurable counts exposed through devlink.

`struct otx2_ptp`, `struct otx2_vf_config`, `struct otx2_tc_flow`, `struct otx2_mac_table`, `struct dev_hw_ops`, and MACsec helper structures provide typed state for PTP clocking, SR-IOV configuration, tc flower offload, unicast filters, hardware operation indirection, and CN10K MACsec.

Inline APIs include `otx2_read64`, `otx2_write64`, `otx2_get_regaddr`, mailbox send helpers, mailbox allocation helper generation via `MBOX_MESSAGES`, DMA map/unmap wrappers, aura allocation/free helpers, `otx2_get_smq_idx`, `otx2_get_total_tx_queues`, `otx2_convert_rate`, and device-family predicates.

## Control Flow

Most implementation files include this header first to receive shared types and prototypes. Probe/setup code fills `struct otx2_nic`, calls `otx2_setup_dev_hw_settings`, initializes mailbox state, then the open path allocates queues and calls resource APIs declared here.

Mailbox control flow starts with generated `otx2_mbox_alloc_msg_*` helpers, sends through `otx2_sync_mbox_msg` or `otx2_sync_mbox_up_msg`, and validates response messages through the common mailbox library.

Register control flow normalizes pseudo block offsets through `otx2_get_regaddr`; NIX offsets are redirected through the runtime `nix_blkaddr`, while NPA and CPT use fixed block addresses. This lets implementation code use logical register macros from `otx2_reg.h`.

Feature state is gated by flags and config symbols. For example, DCB/PFC fields and prototypes are under `CONFIG_DCB`, MACsec helpers are compiled conditionally, and eswitch representor fields depend on `CONFIG_RVU_ESWITCH`.

## Dependencies

The header depends on Linux networking, PCI, IOMMU, PTP, timecounter, devlink, MACsec, page pool, and DCB-adjacent APIs. It also depends on local or platform headers including `mbox.h`, `npc.h`, `rvu.h`, `rvu_trace.h`, `otx2_reg.h`, `otx2_txrx.h`, `otx2_devlink.h`, `qos.h`, `rep.h`, `cn10k_ipsec.h`, and `cn20k.h`.

## Integration Points

`otx2_pf.c` uses the struct definitions and most lifecycle prototypes. `otx2_ethtool.c` consumes stats, RSS, flow, timestamp, queue, and link APIs. `otx2_flows.c` owns most `otx2_flow_config` behavior. `otx2_devlink.c` exposes flow counts through devlink. `otx2_dcbnl.c` uses PFC fields and scheduler prototypes. `otx2_ptp.c` owns `struct otx2_ptp` behavior. `otx2_dmac_flt.c` relies on flow-to-DMAC index mapping.

## Risks

Because this file is a broad shared header, changes can have large compile and runtime blast radius. `struct otx2_nic` layout is consumed by many files, so field semantics must remain consistent across open/stop, mailbox, and control-plane paths. The generated mailbox allocation macro assumes message IDs, request/response types, and `pcifunc` are valid for the active mailbox owner. Inline register access must preserve block-address rewriting or callers may touch the wrong RVU block.

Conditional fields can hide build failures when only one kernel config is tested. Several helpers assume `pfvf->flow_cfg`, queue maps, and mailbox state have already been initialized by the correct lifecycle stage.

## Test and Build Signals

Useful build signals are successful compilation under `CONFIG_DCB`, `CONFIG_MACSEC`, `CONFIG_RVU_ESWITCH`, and CN20K-capable builds, because this header exposes config-dependent fields and prototypes. Runtime signals include successful PF probe, mailbox ready exchange, queue open/stop, ethtool stats, devlink parameter registration, PTP registration, and ntuple/DMAC filter allocation without null dereferences or mismatched capability flags.
