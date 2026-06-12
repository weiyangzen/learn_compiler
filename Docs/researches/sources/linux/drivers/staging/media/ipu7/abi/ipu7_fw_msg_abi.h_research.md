# Research: sources/linux/drivers/staging/media/ipu7/abi/ipu7_fw_msg_abi.h

## Purpose
This header defines the broader IPU7 firmware processing-system/message ABI for device, graph, node, link, task, term, and queue messages. It is the contract for PSYS-style graph/task execution messaging.

## Important APIs/Data Structures
- `enum ipu7_msg_type` defines device open/close, graph open/close, task request/done, log, indirect, and terminal event messages.
- Node structures (`ipu7_msg_node`, profiles, CB profile) describe graph nodes, resources, terminal enable bitmaps, device enable bitmaps, and route bitmaps.
- Link structures describe endpoint pairs, foreign keys, streaming mode, PBK routing, delayed links, and compression options.
- Task structures (`ipu7_msg_task`, `ipu7_msg_task_done`) carry graph/node/frame/fragment IDs and terminal buffer addresses.
- Device and graph open/close structures include message maps and acknowledgement variants.
- Queue macros define PSYS ACK/log/device/task queue IDs and max message sizes.

## Control Flow
A typical flow opens the firmware device, opens a graph made of TLV node/link lists, submits task requests with terminal buffers, receives task-done or term-event responses, then closes graph and device. ACK structures embed common error details from `ipu7_fw_common_abi.h`.

## Dependencies
It includes `ipu7_fw_common_abi.h` for TLV, message headers, addresses, and error primitives.

## Integration Points
The listed Makefile includes PSYS-adjacent core infrastructure, but the direct consumers for these PSYS message structures are outside this work item. The boot config and syscom queue ABI provide the transport these messages use.

## Risks
The header has dense packed TLV contracts, many resource-count maxima, and bitmap sizes derived from device counts. Any mismatch with firmware graph parser expectations can cause graph-open failures or task execution faults. Queue max-size macros must remain consistent with syscom allocation.

## Test/Build Signals
Build coverage is indirect unless PSYS consumers are compiled. Runtime validation would include device open ACK, graph open ACK with task queue info, successful task done responses, and detailed firmware error groups on failures.
