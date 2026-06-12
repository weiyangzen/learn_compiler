# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_vf.h

## Purpose

`qed_vf.h` defines the VF/PF mailbox protocol ABI used by QED virtual functions. It contains TLV headers, request and response payloads, capability bits, status codes, bulletin-board layout, mailbox unions, channel TLV IDs, VF resource state, and public VF helper prototypes.

This header is the contract between the VF implementation in `qed_vf.c`, PF SR-IOV handling, and upper QED Ethernet code.

## Important APIs and Data Structures

- Protocol headers: `struct channel_tlv`, `struct vfpf_first_tlv`, `struct pfvf_tlv`, `struct pfvf_def_resp_tlv`, and `struct channel_list_end_tlv`.
- Acquire structures: `struct vfpf_acquire_tlv`, `struct pfvf_acquire_resp_tlv`, `struct vf_pf_resc_request`, `struct pf_vf_resc`, and capability bits such as `VFPF_ACQUIRE_CAP_QUEUE_QIDS` and `PFVF_ACQUIRE_CAP_QUEUE_QIDS`.
- Queue/vport TLVs: start/stop RX/TX queue structs, vport start/update structs, RSS, multicast, accept mode, VLAN strip, accept-any-VLAN, and SGE/TPA TLVs.
- Filter and tunnel TLVs: `struct vfpf_ucast_filter_tlv`, `struct vfpf_q_mac_vlan_filter`, `struct vfpf_update_tunn_param_tlv`, and `struct pfvf_update_tunn_param_tlv`.
- Coalescing and bulletin TLVs: `struct vfpf_update_coalesce`, `struct vfpf_read_coal_req_tlv`, `struct pfvf_read_coal_resp_tlv`, and `struct vfpf_bulletin_update_mac_tlv`.
- Shared mailbox storage: `union vfpf_tlvs`, `union pfvf_tlvs`, and fixed `TLV_BUFFER_SIZE`.
- Bulletin state: `struct qed_bulletin_content`, `struct qed_bulletin`, and `enum qed_bulletin_bit`.
- VF private state: `struct qed_vf_iov`, which stores coherent mailbox buffers, the mailbox mutex, bulletin shadow, acquire response, status-block pointers, and doorbell mode.

## Control Flow

The header itself has no executable flow, but its layouts encode the expected mailbox flow. A request begins with a `vfpf_first_tlv` carrying a response DMA address, may include additional TLVs, and ends with `CHANNEL_TLV_LIST_END`. The PF replies with one of the structures in `union pfvf_tlvs`; most replies use `pfvf_def_resp_tlv`, while acquire, queue start, tunnel update, and coalesce read have specialized response layouts.

Acquire is the first major protocol stage. The VF sends firmware/HSI versions, OS type, capabilities, requested resources, and bulletin-board address. The PF responds with chip/firmware info, capabilities, doorbell size, resource arrays, stats addresses, port MAC, and negotiated fastpath-HSI version.

Later command flow is organized by `enum CHANNEL_TLV_*`, including vport lifecycle, queue lifecycle, filters, vport update extensions, tunneling, coalescing, QID extension, and bulletin MAC updates.

## Dependencies

- Includes `qed_l2.h` and `qed_mcp.h` for queue, link, tunnel, and MCP-facing types.
- Uses Linux types and helpers made available by surrounding QED headers: fixed-width integers, `BIT()`, `dma_addr_t`, `ETH_ALEN`, and list/mutex-related declarations through dependent includes.
- Depends on QED Ethernet HSI constants such as RSS table/key sizes, maximum queues, fastpath HSI versions, and TPA/filter modes.
- Public prototypes refer to `struct qed_hwfn`, `struct qed_queue_cid`, `struct qed_sp_vport_update_params`, `struct qed_filter_ucast`, `struct qed_filter_mcast`, `struct qed_tunnel_info`, and MCP link structs.

## Integration Points

- `qed_vf.c` is the primary implementation of the prototypes and the direct consumer of every TLV layout.
- PF-side SR-IOV code must parse the same TLV IDs and structures; field ordering and sizes are ABI-sensitive.
- QEDE indirectly depends on the resource getters, link getters, filter functions, and coalescing functions through `qed_eth_ops`.
- Bulletin fields mirror selected MCP link params/state/capabilities because VFs do not directly own full MCP access.
- Conditional `CONFIG_QED_SRIOV` declarations gate most VF helper APIs; non-SRIOV builds should not rely on those functions.

## Risks

- Structure layout changes can break compatibility with older PFs or VFs because mailbox buffers are shared as binary TLVs.
- `TLV_BUFFER_SIZE` is fixed at 1024 bytes; adding extension TLVs without size discipline risks overflow in builders.
- Capability bits carry compatibility behavior. Misinterpreting pre-fastpath-HSI, 100G, queue-QID, or physical-BAR flags can lead to invalid queue addressing.
- Bulletin CRC protects against mid-update reads, but consumers must respect version and CRC checks before trusting fields.
- Several comments document deprecated fields that still must be populated for compatibility, such as single-queue counts and SGE addresses.

## Test and Build Signals

- Compile-time signal: `sizeof(union vfpf_tlvs)` and `sizeof(union pfvf_tlvs)` must fit `TLV_BUFFER_SIZE` through the `tlv_buffer_size` union member design.
- ABI validation should include mixed PF/VF version testing, especially legacy PFs without post-FW-override and queue-QID support.
- Runtime acquire responses should populate resource counts within `PFVF_MAX_QUEUES_PER_VF` and `PFVF_MAX_SBS_PER_VF`.
- Bulletin updates should only be consumed after CRC/version validation in `qed_vf.c`.
- No standalone tests live in the header; coverage comes from building QED SR-IOV and exercising VF probe, queue setup, vport updates, filtering, tunneling, and coalescing.
