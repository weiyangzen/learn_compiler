# Research: sources/linux/drivers/net/ethernet/broadcom/bnx2x/bnx2x_vfpf.c

## Purpose

`bnx2x_vfpf.c` implements the VF/PF mailbox protocol for bnx2x SR-IOV. It contains both VF-side request builders that send TLV messages to the PF and PF-side mailbox dispatch that copies VF requests, validates them, invokes core VF operations from `bnx2x_sriov.c`, and DMA-copies responses back to VF memory. It also implements PF-to-VF bulletin finalization/posting and mailbox enablement.

## Important APIs/Data Structures

- VF-side send APIs include `bnx2x_vfpf_acquire()`, `bnx2x_vfpf_release()`, `bnx2x_vfpf_init()`, `bnx2x_vfpf_close_vf()`, `bnx2x_vfpf_setup_q()`, `bnx2x_vfpf_config_mac()`, `bnx2x_vfpf_config_rss()`, `bnx2x_vfpf_set_mcast()`, `bnx2x_vfpf_update_vlan()`, and `bnx2x_vfpf_storm_rx_mode()`.
- PF-side mailbox APIs include `bnx2x_vf_enable_mbx()`, `bnx2x_vf_mbx_schedule()`, `bnx2x_vf_mbx()`, `bnx2x_post_vf_bulletin()`, and `bnx2x_vf_bulletin_finalize()`.
- TLV helpers `bnx2x_add_tlv()`, `bnx2x_vfpf_prep()`, `bnx2x_vfpf_finalize()`, `bnx2x_search_tlv_list()`, and `bnx2x_tlv_supported()` handle request/response formatting and mailbox locking.
- `bnx2x_send_msg2pf()` is the VF-side transport primitive: writes the guest mailbox DMA address into CSDM global VF channel registers, triggers PF firmware, and polls the done/status byte.
- `bnx2x_copy32_vf_dmae()` is the PF-side DMAE primitive for copying TLV buffers between PF memory and VF guest physical memory.
- PF request handlers include acquire/init/setup queue/filter/teardown/close/release/RSS/TPA paths, backed by `struct bnx2x_virtf`, `struct bnx2x_vf_mbx`, and TLV unions from the VF/PF protocol header.

## Control Flow

VF-side requests follow a common pattern. `bnx2x_vfpf_prep()` locks `bp->vf2pf_mutex`, clears the shared VF mailbox, writes the first TLV header, and sets the response offset. The request builder fills the TLV body, appends `CHANNEL_TLV_LIST_END`, optionally dumps the TLV list, and calls `bnx2x_send_msg2pf()`. The send routine samples the bulletin first and aborts if the PF marked the channel down, writes the message address to CSDM, triggers `addr_valid`, and polls until PF writes a nonzero response status. The request function then interprets `PFVF_STATUS_*` and unlocks via `bnx2x_vfpf_finalize()`.

VF acquire is the richest VF-side flow. It reads the VF ID through the ME register trap, requests queue/SB/filter resources, advertises extended bulletin and VLAN-filter capabilities, asks for physical port ID, and retries with PF-recommended resource counts on `PFVF_STATUS_NO_RESOURCE`. On success it copies the acquire response into `bp->acquire_resp`, extracts physical port ID and fastpath HSI support, initializes VF chip/device fields, doorbell size, IGU base SB, VLAN credits, firmware version, and possibly the current MAC address.

PF-side mailbox flow starts with firmware event delivery to `bnx2x_vf_mbx_schedule()`, which records the VF message address in the per-VF mailbox object, sets an event bit, and schedules IOV work. `bnx2x_vf_mbx()` consumes pending event bits, DMAE-copies the VF request into PF mailbox memory, snapshots the first TLV, clears the response union, and dispatches through `bnx2x_vf_mbx_request()`.

`bnx2x_vf_mbx_request()` ignores requests from `VF_LOST`, locks the per-VF PF/VF channel for supported TLVs, and dispatches by TLV type. Acquire validates old-driver doorbell behavior and fastpath HSI compatibility, calls `bnx2x_vf_acquire()`, records bulletin address/capabilities, and returns a detailed acquire response. Init records VF stats mapping/stride, calls `bnx2x_vf_init()`, sets stats coalescing, and updates link bulletin for long-bulletin VFs. Setup queue converts VF queue TLV parameters into bnx2x queue init/setup parameters, initializes leading queue objects, and calls `bnx2x_vf_queue_setup()`. Filter requests validate PF-forced MAC/VLAN policy, build MAC/VLAN filter lists, configure rxmode and multicast filters, and respond. RSS and TPA handlers validate sizes/flags and invoke core VF RSS/TPA update helpers.

Responses are prepared by `bnx2x_vf_mbx_resp_single_tlv()` or acquire-specific response construction. `bnx2x_vf_mbx_resp_send_msg()` writes status, DMAE-copies the response body to VF memory first, acknowledges firmware mailbox state, then DMAE-copies the first 64-bit response header/status last so the VF does not observe an incomplete response. It unlocks the VF channel after the response path.

Bulletin posting uses `bnx2x_vf_bulletin_finalize()` to set legacy or extended length and CRC, and `bnx2x_post_vf_bulletin()` to increment version and DMA-copy PF-local bulletin content to the VF's bulletin address when the VF is acquired or enabled.

## Dependencies

The file includes `bnx2x.h`, `bnx2x_cmn.h`, and Linux CRC32. It relies on the TLV protocol types, bulletin layouts, status codes, flags, and resource structures from the bnx2x VF/PF protocol header included through core bnx2x headers. PF-side handlers call many core SR-IOV APIs from `bnx2x_sriov.c`, including VF acquire/init/queue/filter/RSS/TPA/close/free and link update. It also depends on DMAE helpers, CSDM/PXP register definitions, netdev multicast iteration, queue/fastpath fields, and bulletin sampling from `bnx2x_sriov.c`.

## Integration Points

- VF driver load uses `bnx2x_vfpf_acquire()`, `bnx2x_vfpf_init()`, then queue/filter/RSS/rxmode setup calls.
- VF driver unload uses queue teardown, MAC removal, `CHANNEL_TLV_CLOSE`, IRQ/NAPI teardown, and optionally release.
- PF firmware mailbox events are routed by `bnx2x_iov_task()` in `bnx2x_sriov.c` into `bnx2x_vf_mbx()`.
- PF-side mailbox handlers are thin adapters over the core VF lifecycle/queue/filter functions in `bnx2x_sriov.c`.
- Bulletin handling bridges PF administrative changes and VF-side sampling in `bnx2x_sample_bulletin()`.

## Risks

- Mailbox response ordering is subtle: the response status/header must be copied last, after the body and firmware ack, or the VF can consume a partial response.
- Guest-provided mailbox, status block, stats, and bulletin addresses are copied via DMAE; incorrect length, alignment, or VF ID fields can corrupt guest/PF memory.
- Acquire compatibility checks intentionally reject some old Linux VF drivers to avoid doorbell/CID mismatch that would require FLR recovery.
- PF-forced MAC/VLAN policy must be consistently enforced in mailbox validation or guests can bypass administrator constraints.
- RSS validation guards against known firmware asserts when UDP flags are set without matching TCP capability bits.
- Unknown TLVs are handled differently depending on VF state; early unknown requests may only be firmware-acked because no response address is trustworthy.

## Test/Build Signals

- Build coverage requires SR-IOV protocol structures and `CONFIG_BNX2X_SRIOV` support.
- Runtime success signals include VF acquire retries converging, init/setup queue responses returning success, multicast/MAC/VLAN/RSS/rxmode requests completing, and close/release flows completing without mailbox timeouts.
- Negative tests should cover channel-down bulletin handling, PF timeout in `bnx2x_send_msg2pf()`, invalid VF ID, unsupported TLV, old-driver doorbell rejection, oversized multicast list, forced MAC mismatch, hypervisor VLAN rejection, invalid RSS sizes/flags, and invalid TPA limits.
