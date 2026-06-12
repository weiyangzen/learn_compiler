# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hclge_mbx.h

## Purpose
`hclge_mbx.h` defines the HNS3 PF/VF mailbox ABI. It enumerates mailbox opcodes and subcodes, declares packed wire-format request/response structures, defines async response queue storage, and provides ring pointer movement helpers for mailbox command queues.

## Important APIs/Data Structures
`enum HCLGE_MBX_OPCODE` covers VF-to-PF requests such as reset, MAC/VLAN changes, ring-vector mapping, RSS/key/config queries, queue reset, keepalive, MTU, and table handling, plus PF/M7 pushed events such as reset, link status/mode, VLAN/promisc info, FLR status, and NCSI errors. Subcode enums refine MAC/VLAN/table operations. Structures include `hclge_ring_chain_param`, `hclge_basic_info`, `hclgevf_mbx_resp_status`, `hclge_respond_to_vf_msg`, `hclge_vf_to_pf_msg`, `hclge_pf_to_vf_msg`, command descriptors for VF-to-PF/PF-to-VF traffic, link/mode/VLAN/queue/MTU payloads, `hclgevf_mbx_arq_ring`, and `hclge_mbx_ops_param`.

## Control Flow
The header itself does not execute. Runtime mailbox code creates command descriptors using these structures, marks whether a response is needed with `HCLGE_MBX_NEED_RESP_B`, matches synchronous responses using `match_id`, queues async PF messages in `hclgevf_mbx_arq_ring`, and dispatches PF handlers through `hclge_mbx_ops_fn` entries keyed by opcode.

## Dependencies
It includes Linux init, mutex, and type headers. It forward-declares PF/VF device types used by mailbox code. Packed structures use little-endian integer types because these payloads cross hardware/firmware boundaries.

## Integration Points
PF mailbox implementation and VF mailbox implementation include this header to share the same ABI. The netdev, RSS, VLAN, MAC filter, reset, link, MTU, queue, and interrupt-vector paths depend on these message formats when a VF asks the PF or firmware for privileged operations.

## Risks
This is a stable hardware/driver ABI: changing opcode values, field ordering, packing, lengths, or endian types can break PF/VF communication. `HCLGE_MBX_MAX_MSG_SIZE`, response size, ring chain parameter count, and async queue dimensions must match command descriptor limits. Synchronous response state uses a mutex and match IDs; misuse can associate a response with the wrong request. Pointer-move macros mutate ring indices and should only be used on initialized rings.

## Test/Build Signals
Build validation comes from PF and VF mailbox code compiling against these definitions. Runtime signals include successful VF probe, PF/VF API negotiation, MAC/VLAN/RSS/MTU operations from VFs, link-status push delivery, queue-vector mapping, reset notifications, and absence of mailbox timeout logs.
