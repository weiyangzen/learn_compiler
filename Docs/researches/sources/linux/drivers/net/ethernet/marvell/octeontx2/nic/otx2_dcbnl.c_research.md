# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/nic/otx2_dcbnl.c

## Purpose

`otx2_dcbnl.c` implements Data Center Bridging support for IEEE priority flow control on the RVU NIC. It exposes DCBNL PFC get/set hooks, configures CGX/RPM priority pause behavior through mailbox messages, allocates and updates per-priority transmit scheduler queues, and updates receive queue backpressure IDs for PFC traffic classes.

## Important APIs and Data Structures

The file exports `otx2_pfc_txschq_config`, `otx2_pfc_txschq_alloc`, `otx2_pfc_txschq_update`, `otx2_pfc_txschq_stop`, `otx2_config_priority_flow_ctrl`, `otx2_update_bpid_in_rqctx`, and `otx2_dcbnl_set_ops`.

`pfvf->pfc_en` is the active priority bitmap. `pfvf->pfc_schq_list` stores PFC scheduler queue IDs by scheduler level and priority. `pfvf->pfc_alloc_status` records which priorities have dedicated PFC scheduler resources. `pfvf->queue_to_pfc_map` prevents conflicting receive queue to priority mappings.

The DCBNL-facing APIs are `otx2_dcbnl_ieee_getpfc`, `otx2_dcbnl_ieee_setpfc`, `otx2_dcbnl_getdcbx`, and `otx2_dcbnl_setdcbx`, registered through `struct dcbnl_rtnl_ops`.

## Control Flow

PFC configuration begins in `otx2_dcbnl_ieee_setpfc`. The driver saves the previous bitmap, updates `pfvf->pfc_en`, verifies enabled priorities are representable by current Tx queue count, sends a CGX/RPM PFC configuration mailbox request, configures NIX backpressure, and updates PFC Tx schedulers.

Scheduler allocation is per priority. `otx2_pfc_txschq_alloc_one` asks AF for one scheduler queue per level up to the link configuration level, stores returned scheduler IDs, and reuses normal scheduler IDs for higher/common levels. `otx2_pfc_txschq_config` then programs scheduler hierarchy by calling `otx2_txschq_config` for each allocated PFC priority and level.

`otx2_pfc_txschq_update` handles runtime bitmap changes. It may stop queues, flush an SMQ, free a disabled priority's scheduler queues, allocate newly enabled priorities, rewrite SQ-to-SMQ mappings through NIX AQ requests, and finally reconfigure PFC schedulers.

Receive backpressure mapping is updated by `otx2_update_bpid_in_rqctx`, which stops carrier/queues if the interface is up, writes BPID into CQ and NPA aura contexts, then restores carrier/queues.

## Dependencies

This file depends on `otx2_common.h` for NIC state, mailbox helpers, PFC arrays, and prototypes. It uses mailbox message types for NIX scheduler allocation, NIX/CN10K SQ AQ writes, NPA AQ writes, CGX PFC config, and NIX backpressure control. It also depends on Linux DCBNL types such as `struct ieee_pfc` and `struct dcbnl_rtnl_ops`.

## Integration Points

`otx2_pf.c` calls the PFC allocation/configuration hooks during hardware resource initialization and stops them during resource teardown. The Tx queue selection logic in `otx2_pf.c` uses `pfc_alloc_status` to steer VLAN priority traffic to matching queues. `otx2_flows.c` calls `otx2_update_bpid_in_rqctx` for VLAN ntuple rules that become PFC flow-control rules. `otx2_common.h` exposes these APIs behind `CONFIG_DCB`.

## Risks

The implementation mixes mailbox operations with netdev queue stop/start operations. Incorrect lock ordering around `mbox->lock`, SMQ flush, and queue control can produce deadlocks or traffic stalls. Queue count validation is essential because enabled PFC priorities map directly to Tx queue indexes.

Runtime rollback in `otx2_dcbnl_ieee_setpfc` is partial: it disables backpressure and scheduler state after errors, then restores the previous bitmap and CGX/RPM config. Any future changes must preserve this rollback path. `otx2_update_bpid_in_rqctx` logs AQ allocation failures but does not propagate them to its caller.

## Test and Build Signals

This file only builds when DCB support is enabled. Good signals include successful `CONFIG_DCB` builds, DCBNL operations accepting only host IEEE DCBX mode, PFC enable failures when Tx queues are insufficient, no queue hangs after enabling/disabling PFC while the interface is running, and expected mailbox responses for CGX PFC, NIX backpressure, scheduler allocation, SQ mapping, CQ context, and aura context updates.
