# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_mbx.c

## Purpose

`hclge_mbx.c` implements PF-side mailbox handling for messages arriving from HNS3 VFs and firmware/IMP sources. It parses the command receive queue, validates VF ids, dispatches mailbox opcodes through a handler table, mutates vport state, sends synchronous responses when requested, and pushes asynchronous notifications such as reset, link status, and port-base VLAN updates.

## Important APIs and Data Structures

- `hclge_mbx_handler(struct hclge_dev *hdev)` drains the PF command receive queue and dispatches mailbox messages.
- `hclge_inform_vf_reset()`, `hclge_inform_reset_assert_to_vf()`, `hclge_push_vf_link_status()`, and `hclge_push_vf_port_base_vlan_info()` send PF-to-VF notifications.
- `hclge_gen_resp_to_vf()` creates synchronous PF-to-VF responses with status and optional response payload.
- `hclge_send_mbx_msg()` is the common async mailbox send helper.
- Ring/vector helpers parse mailbox ring-chain parameters into `struct hnae3_ring_chain_node` and call `hclge_bind_ring_with_vector()`.
- MAC/VLAN handlers call `hclge_update_mac_list()`, `hclge_update_mac_node_for_dev_addr()`, `hclge_set_vlan_filter()`, `hclge_en_hw_strip_rxvtag()`, and `hclge_enable_vport_vlan_filter()`.
- Query handlers fill response structs/data for queue info, queue depth, basic PF caps, MAC address, media type, queue id in PF, RSS key chunks, and ring-vector map.
- `hclge_mbx_ops_list[]` maps mailbox opcodes to handler functions.
- `struct hclge_mbx_ops_param` carries the target vport, raw request, and response buffer through the dispatcher.

## Control Flow

The top-level loop in `hclge_mbx_handler()` continues until the CRQ tail equals `next_to_use`. For each descriptor it checks command queue availability, validates the RX output-valid bit and source VF id, traces the incoming mailbox, clears the response buffer, selects `hdev->vport[req->mbx_src_vfid]`, and calls `hclge_mbx_request_handling()`. After processing it clears the descriptor flag, advances the CRQ pointer, and finally writes back `HCLGE_COMM_NIC_CRQ_HEAD_REG`.

`hclge_mbx_request_handling()` indexes `hclge_mbx_ops_list` by `req->msg.code`, runs the handler, and sends a response if the request marked `HCLGE_MBX_NEED_RESP_B` and the opcode is below the VF FLR status threshold. It stores handler return status in the response and warns if processing appears late relative to `last_mbx_scheduled`.

Handlers fall into three patterns. State mutation handlers update vport fields and schedule the PF service task, for example promiscuous mode and link-change handling. Direct configuration handlers call existing PF helpers and return errors to the VF, such as MAC, VLAN, MTU, queue reset, and VF reset. Query handlers populate bounded response payloads or send async mailbox messages for link mode/status.

## Dependencies

- Includes `hclge_main.h`, `hclge_mbx.h`, `hnae3.h`, `hclge_comm_rss.h`, and `hclge_trace.h`.
- Relies on firmware command descriptors and opcodes through `hclge_cmd_setup_basic_desc()` and `hclge_cmd_send()`.
- Uses mailbox structure definitions and constants from the HCLGE mailbox header.
- Depends on vport and PF helper APIs declared in `hclge_main.h`.
- Uses Linux networking helpers for MAC address validation/copying, jiffies timing, bit operations, and error codes.

## Integration Points

- Called from the PF service path when mailbox service is scheduled by vector0/CRQ events.
- Coordinates with VF driver mailbox protocol: response status is encoded as an unsigned 16-bit absolute errno, and response data is capped to `HCLGE_MBX_MAX_RESP_DATA_SIZE`.
- Uses tracepoints `hclge_pf_mbx_get` and `hclge_pf_mbx_send` for mailbox observability.
- Dispatches into MAC table, VLAN table, reset, queue mapping, RSS, MTU, link, NCSI reset, and vport lifecycle subsystems.
- Pushes reset/link/VLAN notifications back to individual VFs using `HCLGEVF_OPC_MBX_PF_TO_VF`.

## Risks

- `hclge_mbx_ops_list[param->req->msg.code]` assumes opcode has already been bounded by protocol constraints; an out-of-range opcode would be unsafe if not guaranteed by structure/protocol definitions.
- VF-provided ring, queue, RSS key, and MAC/VLAN fields must remain tightly validated. The file validates ring count, TQP index, queue id, RSS key index, and unicast MAC ownership, but malformed mailbox layouts are still sensitive.
- Some handlers perform asynchronous state changes by scheduling the service task, so immediate VF responses may acknowledge queued work rather than completed hardware programming.
- Response status conversion uses `abs(errno)` and u16 storage, so unusual positive or very large status values are normalized or forced to `EIO`.
- `hclge_send_mbx_msg()` copies `msg_len` bytes into descriptor payload; its length check must remain aligned with the actual PF-to-VF command structure payload.
- VF liveness and notification bits are bitfields in `vport->state`/`need_notify`; concurrent reset or FLR paths must coordinate with mailbox processing.

## Test and Build Signals

- Build signals include successful compilation with mailbox structures, tracepoint generation, and PF/VF command opcodes available.
- Runtime test signals include VF probe receiving basic info, queue info, queue depth, MAC address, media type, RSS key chunks, link status, and successful ring-vector mapping.
- Exercise negative paths with invalid VF id, invalid TQP index, invalid queue id, invalid RSS key index, unauthorized MAC change, and overlong response/message lengths.
- Reset and FLR tests should verify reset notifications, VF table cleanup, VF uninit cleanup, and queue reset response semantics.
- Tracefs should expose `hclge_pf_mbx_get` and `hclge_pf_mbx_send` events when tracing is enabled.
