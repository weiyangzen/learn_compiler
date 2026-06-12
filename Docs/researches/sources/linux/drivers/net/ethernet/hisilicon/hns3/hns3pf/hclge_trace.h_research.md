# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_trace.h

## Purpose

`hclge_trace.h` defines tracepoints for HNS3 PF mailbox and command descriptor activity. It provides structured trace events for PF mailbox receive/send paths and generic/special PF command send/get paths, enabling runtime debugging through Linux trace infrastructure.

## Important APIs and Data Structures

- Trace system name is `hns3`.
- Length macros:
  - `PF_DESC_LEN` records a full `struct hclge_desc` as u32 words for special command tracing.
  - `PF_GET_MBX_LEN` records a VF-to-PF mailbox command as u32 words.
  - `PF_SEND_MBX_LEN` records a PF-to-VF mailbox command as u32 words.
- `TRACE_EVENT(hclge_pf_mbx_get)` logs incoming VF-to-PF mailbox messages with VF id, opcode, subcode, PCI name, netdev name, and raw mailbox data.
- `TRACE_EVENT(hclge_pf_mbx_send)` logs outgoing PF-to-VF mailbox messages with destination VF id, opcode, PCI name, netdev name, and raw mailbox data.
- `DECLARE_EVENT_CLASS(hclge_pf_cmd_template)` plus `hclge_pf_cmd_send` and `hclge_pf_cmd_get` log standard command descriptors.
- `DECLARE_EVENT_CLASS(hclge_pf_special_cmd_template)` plus `hclge_pf_special_cmd_send` and `hclge_pf_special_cmd_get` log raw descriptor-sized special commands.

## Control Flow

This header contributes tracepoint definitions at compile time. Runtime control flow occurs where implementation files call generated functions such as `trace_hclge_pf_mbx_get()` and `trace_hclge_pf_mbx_send()`. `hclge_mbx.c` defines `CREATE_TRACE_POINTS` before including this header, which causes the tracepoint storage and metadata to be emitted there.

## Dependencies

- Linux tracepoint infrastructure from `<linux/tracepoint.h>`.
- HCLGE types must be visible to the includer: `struct hclge_dev`, `struct hclge_desc`, `struct hclge_mbx_vf_to_pf_cmd`, `struct hclge_mbx_pf_to_vf_cmd`, and `struct hclge_comm_hw`.
- Uses `pci_name()`, netdev name access through `hdev->vport[0].nic.kinfo.netdev`, endian conversion helpers, and `__print_array()`.

## Integration Points

- Included by `hclge_mbx.c` with `CREATE_TRACE_POINTS` to define mailbox tracepoints.
- Command queue code can include it without `CREATE_TRACE_POINTS` to call command trace events.
- Exposed to Linux tracing under the `hns3` trace system when built with tracing support.
- `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE hclge_trace` support kernel trace header generation.

## Risks

- Tracepoints dereference `hdev->vport[0].nic.kinfo.netdev->name`; callers must avoid tracing before that netdev pointer is valid or after it is torn down.
- Raw descriptor/mailbox arrays may expose low-level hardware or configuration data in trace logs.
- Length macros depend on command/mailbox structure sizes being multiples appropriate for u32 array copying.
- The header guard and `TRACE_HEADER_MULTI_READ` pattern must remain compatible with kernel tracepoint generation.

## Test and Build Signals

- Build should generate tracepoint code without duplicate definitions when exactly one C file defines `CREATE_TRACE_POINTS`.
- Runtime tracing should show `hclge_pf_mbx_get` and `hclge_pf_mbx_send` events during VF mailbox traffic.
- Command tracing should show opcode, flags, return values, descriptor index/count, and data arrays when command tracepoints are called.
