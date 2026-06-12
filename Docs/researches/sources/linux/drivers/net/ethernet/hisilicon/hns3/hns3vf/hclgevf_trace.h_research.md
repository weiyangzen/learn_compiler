# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3vf/hclgevf_trace.h

## Purpose
`hclgevf_trace.h` defines HNS3 VF tracepoints for mailbox traffic and command descriptor traffic. It gives runtime observability into PF/VF mailbox send/receive paths and command queue descriptor send/get paths without changing driver behavior.

## Important APIs/data structures
The trace events are `hclge_vf_mbx_get`, `hclge_vf_mbx_send`, `hclge_vf_cmd_send`, and `hclge_vf_cmd_get`. `VF_GET_MBX_LEN` and `VF_SEND_MBX_LEN` determine raw mailbox payload array sizes. The command events share `DECLARE_EVENT_CLASS(hclge_vf_cmd_template)` and record opcode, flag, retval, reserved field, descriptor index/count, PCI name, and descriptor data.

## Control flow
This header is included with `CREATE_TRACE_POINTS` in `hclgevf_mbx.c`, which instantiates the tracepoints. Mailbox send and receive paths call the mailbox trace events around descriptor traffic. Command tracing is wired through `hclgevf_cmq_ops` in `hclgevf_main.c`, which traces descriptor sends and synchronous responses.

## Dependencies
The file depends on `<linux/tracepoint.h>` and on mailbox, device, and command descriptor structures already visible to the including translation unit. It also depends on `trace/define_trace.h` and sets `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` so the trace generator can find this header.

## Integration points
The mailbox and command queue code use these tracepoints as diagnostic hooks. Users can enable the `hns3` trace system to inspect VF mailbox opcodes, subopcodes, raw mailbox data, and command queue descriptors.

## Risks
Tracepoint fields dereference `hdev->pdev` and `hdev->nic.kinfo.netdev->name`; tracing before NIC state is fully registered would be unsafe, and the send path guards mailbox tracing on `HCLGEVF_STATE_NIC_REGISTERED`. Changes to mailbox descriptor layouts must update the raw array sizing. Trace definitions must remain compatible with kernel trace macro expectations.

## Test/build signals
Successful tracepoint generation is the main build signal. Runtime signals include trace event availability under the `hns3` system and correct event records when mailbox or command queue tracing is enabled.
