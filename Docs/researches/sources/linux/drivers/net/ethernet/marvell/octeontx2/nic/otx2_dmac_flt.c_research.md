# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/nic/otx2_dmac_flt.c

## Purpose

`otx2_dmac_flt.c` manages CGX/RPM destination MAC filter entries used as a hardware DMAC whitelist alongside NPC/MCAM ntuple flows. It adds, removes, updates, and counts DMAC filters and maps flow bitmap positions to CGX/RPM filter indexes returned by firmware.

## Important APIs and Data Structures

The exported APIs are `otx2_dmacflt_add`, `otx2_dmacflt_remove`, `otx2_dmacflt_get_max_cnt`, and `otx2_dmacflt_update`.

The key shared data is `pf->flow_cfg->bmap_to_dmacindex`, which stores the CGX/RPM returned index for each local DMAC filter bitmap position, and `pf->flow_cfg->dmacflt_max_flows`, which stores capacity discovered from firmware.

Mailbox request/response types include `cgx_mac_addr_add_req/rsp`, `cgx_mac_addr_set_or_get`, `cgx_mac_addr_del_req`, `cgx_mac_addr_reset_req`, `cgx_max_dmac_entries_get_rsp`, and `cgx_mac_addr_update_req/rsp`.

## Control Flow

`otx2_dmacflt_get_max_cnt` sends a mailbox request for maximum DMAC entries and stores the returned capacity in flow configuration.

`otx2_dmacflt_add` chooses between normal add and PF MAC add. If the requested MAC equals the netdev address, it uses the set path with the stored index; otherwise it sends a CGX/RPM add request and stores the returned filter index at the bitmap position.

`otx2_dmacflt_remove` similarly distinguishes PF MAC removal from normal removal. PF MAC removal resets the indexed entry, while normal removal deletes the indexed entry.

`otx2_dmacflt_update` sends a MAC update request using the existing mapped index and then refreshes `bmap_to_dmacindex[bit_pos]` from the response, because firmware may return a different index.

All hardware operations serialize through `pf->mbox.lock`.

## Dependencies

The file includes `otx2_common.h` for NIC state, mailbox helpers, flow configuration, and Ethernet address helpers. It depends on CGX/RPM mailbox message definitions and firmware behavior for index assignment and capacity reporting.

## Integration Points

`otx2_flows.c` decides whether an ethtool rule should be installed as a DMAC filter, manages the local bitmap, adds an implicit PF MAC filter, and calls these APIs for add/remove/update/reinstall. `otx2_mcam_flow_init` calls the capacity query and allocates the bitmap-to-index map. `otx2_pf.c` reinstalls DMAC filters during interface open.

## Risks

Correctness depends on keeping the flow bitmap and firmware index map synchronized. If an add or update fails after the caller modifies the bitmap, later remove/update operations may target the wrong index. The PF MAC path has special semantics and uses reset rather than delete, so changes must preserve that distinction.

`otx2_dmacflt_do_remove` accepts a MAC parameter but only uses the index; callers must pass a valid mapped index. Capacity can be zero, in which case DMAC filter support must remain disabled.

## Test and Build Signals

Runtime signals include successful max-count discovery, `OTX2_FLAG_DMACFLTR_SUPPORT` only when capacity and map allocation succeed, correct add/update/remove mailbox responses, PF MAC reset behavior when the final user DMAC filter is removed, and successful reinstall of active filters after interface reopen. Build coverage should include both CGX and RPM-capable configurations.
