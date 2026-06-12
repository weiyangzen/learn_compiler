# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3vf/hclgevf_mbx.c

## Purpose
`hclgevf_mbx.c` implements the VF side of HNS3 PF/VF mailbox communication. It sends mailbox descriptors to the PF, waits for synchronous responses when required, handles command receive queue mailbox events, and defers asynchronous PF notifications into the VF service task.

## Important APIs/data structures
The main exported functions are `hclgevf_send_mbx_msg()`, `hclgevf_mbx_handler()`, and `hclgevf_mbx_async_handler()`. The code uses `struct hclgevf_mbx_resp_status` for synchronous response tracking and `struct hclgevf_mbx_arq_ring` for async received messages. Mailbox payload structures include `struct hclge_vf_to_pf_msg`, `struct hclge_mbx_vf_to_pf_cmd`, `struct hclge_mbx_pf_to_vf_cmd`, and async payloads for link status, link mode, reset, VLAN, and promisc notifications.

## Control flow
`hclgevf_send_mbx_msg()` builds an `HCLGEVF_OPC_MBX_VF_TO_PF` command descriptor and either sends it asynchronously or, for response-requiring requests, locks `mbx_mutex`, resets response state, tags the request with `match_id`, sends it, and polls for `received_resp`. `hclgevf_mbx_handler()` drains the command receive queue, validates descriptor ownership, traces the incoming mailbox, handles PF response messages immediately, queues supported async notifications, and writes back the CRQ head. `hclgevf_mbx_async_handler()` drains the async queue from service context and applies link status, link mode, reset pending state, port-base VLAN changes, and promisc notices.

## Dependencies
This file depends on mailbox opcodes and payload layouts from `hclge_mbx.h`, VF device state and scheduling helpers from `hclgevf_main.h`, HNAE3 reset types, command queue register helpers, and tracepoints from `hclgevf_trace.h`. It uses memory barriers so response payload data is visible before/after `received_resp` changes.

## Integration points
The core VF driver calls `hclgevf_send_mbx_msg()` for PF-mediated operations such as resources, MAC, VLAN, link, RSS key, MTU, reset, and keepalive. The misc IRQ handler calls `hclgevf_mbx_handler()` when vector0 reports a command receive queue event. Async handling calls back into main-file helpers to update link status, schedule reset service, and process port-base VLAN state.

## Risks
Response matching is sensitive to `match_id`, opcode, subopcode, and timeout behavior. Missing memory barriers or incorrect mutex scope could expose stale response payloads. Async queue overflow drops PF notifications, which can leave link or reset state stale. Any new async opcode must be queued in the IRQ handler and consumed in service context to avoid doing slow work in interrupt context.

## Test/build signals
Build signals are successful compilation with tracepoint generation enabled by `CREATE_TRACE_POINTS`. Runtime signals include successful synchronous mailbox calls, no timeout messages from `hclgevf_get_mbx_resp()`, no async queue full warnings, correct link update delivery, and reset scheduling when PF sends `HCLGE_MBX_ASSERTING_RESET`.
