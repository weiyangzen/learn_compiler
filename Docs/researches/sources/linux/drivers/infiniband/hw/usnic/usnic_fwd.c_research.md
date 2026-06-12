# Research: sources/linux/drivers/infiniband/hw/usnic/usnic_fwd.c

## Purpose
This file manages PF-side forwarding state and firmware filter/QP commands for usNIC. It translates QP group flow requirements into enic device commands that steer packets to VF queues.

## Important APIs/Data Structures
Public APIs include `usnic_fwd_dev_alloc/free`, state setters for MAC/IP/link/MTU, `usnic_fwd_alloc_flow`, `usnic_fwd_dealloc_flow`, `usnic_fwd_enable_qp`, and `usnic_fwd_disable_qp`. It uses `struct usnic_fwd_dev`, `struct usnic_fwd_flow`, `struct usnic_filter_action`, enic `struct filter`, `struct filter_action`, and TLV command buffers.

## Control Flow
Allocation snapshots the PF netdev name and initializes a lock. Flow allocation builds filter/action TLVs in coherent DMA memory, checks link readiness, validates IPv4 filters against the tracked PF address/port, issues `CMD_ADD_FILTER` through `enic_api_devcmd_proxy_by_index`, and returns a flow handle. Flow deletion sends `CMD_DEL_FILTER` and treats deletion failures as logged-but-unrecoverable success. QP enable/disable proxy `CMD_QP_ENABLE`/`CMD_QP_DISABLE`.

## Dependencies
It depends on Linux netdevice/PCI APIs, enic firmware command APIs, common packet header constants, `usnic_fwd.h`, and logging macros.

## Integration Points
`usnic_ib_main.c` owns PF forwarding device lifetime and updates MAC/IP/link/MTU from netdev notifiers. `usnic_ib_qp_grp.c` creates forwarding flows and enables/disables queue pairs during QP state transitions.

## Risks
Filter correctness depends on synchronized forwarding state under `ufdev->lock`. Flow deletion intentionally masks firmware delete errors, which avoids teardown failures but can hide leaked firmware filters. IPv4 validation rejects filters if the PF has no address or the socket address does not match tracked state.

## Test/Build Signals
Build signals require enic headers and firmware command symbols. Runtime signals are successful `CMD_ADD_FILTER`, `CMD_DEL_FILTER`, `CMD_QP_ENABLE`, and `CMD_QP_DISABLE` logs while creating, transitioning, and destroying QP groups.
