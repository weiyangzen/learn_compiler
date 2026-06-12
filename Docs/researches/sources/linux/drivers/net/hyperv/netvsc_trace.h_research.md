# Research: sources/linux/drivers/net/hyperv/netvsc_trace.h

## Purpose

`netvsc_trace.h` declares tracepoints for observing Hyper-V netvsc RNDIS and NVSP control/data messages. It maps numeric protocol message types to symbolic names and defines trace event payloads for send/receive activity without adding behavior to the driver datapath.

## Important APIs/Data Structures

- `TRACE_SYSTEM netvsc` names the trace subsystem.
- `TRACE_DEFINE_ENUM()` registers RNDIS and NVSP message constants so trace output can display stable symbolic values.
- `show_rndis_type()` and `show_nvsp_type()` format protocol message types through `__print_symbolic()`.
- `DECLARE_EVENT_CLASS(rndis_msg_class)` captures common fields for RNDIS send and receive events: netdev name, queue id, request id, message type, and message length.
- `DEFINE_EVENT(rndis_msg_class, rndis_send)` and `DEFINE_EVENT(rndis_msg_class, rndis_recv)` instantiate the two RNDIS events.
- `TRACE_EVENT(nvsp_send)`, `TRACE_EVENT(nvsp_send_pkt)`, and `TRACE_EVENT(nvsp_recv)` cover NVSP control messages and RNDIS packet send metadata.

## Control Flow

- Trace callers pass already-available driver objects into the generated tracepoint functions.
- For RNDIS events, the fast-assign block copies `ndev->name`, queue id, request id from `msg->msg.init_req.req_id`, the RNDIS type, and length into the trace entry.
- `nvsp_send` records the device and `msg->hdr.msg_type`.
- `nvsp_send_pkt` records device, subchannel index, packet channel type, send-buffer section index, and section size.
- `nvsp_recv` records device, subchannel index, and received NVSP message type.
- The final `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` section lets `<trace/define_trace.h>` locate this header when `CREATE_TRACE_POINTS` is set.

## Dependencies

- Linux tracepoint macros from `<linux/tracepoint.h>` and `<trace/define_trace.h>`.
- RNDIS constants, NVSP constants, `struct rndis_message`, `struct nvsp_message`, `struct vmbus_channel`, and `struct nvsp_1_message_send_rndis_packet` from the Hyper-V network driver headers included before or with this header.
- Netdevice naming through `struct net_device`.

## Integration Points

- `netvsc_trace.c` instantiates the tracepoints by defining `CREATE_TRACE_POINTS`.
- `rndis_filter.c` and other Hyper-V network paths can call the generated `trace_*` helpers at protocol boundaries.
- Kernel tracing consumers use these events to correlate host/guest protocol negotiation, RNDIS request completion, subchannel operations, and packet send buffer usage.

## Risks

- The RNDIS event class assumes the request id is located at the common request/response field position represented by `msg->msg.init_req.req_id`; changes to message layout expectations could misreport ids for unusual messages.
- Not all NVSP/RNDIS constants are necessarily listed. Unknown or newer protocol types may display as raw numbers unless the enum table is extended.
- Tracepoint argument dereferences are lightweight but still require valid objects; callers must not trace after freeing the netdev, channel, or message buffer.

## Test/Build Signals

- Build signal: including this header from both normal callers and the `CREATE_TRACE_POINTS` translation unit should compile without multiple-definition or missing-include failures.
- Runtime signal: trace output should format known RNDIS messages as names such as `PACKET`, `QUERY`, or `SET_C`, and known NVSP messages as names such as `INIT`, `SEND_RNDIS_PKT`, or `SUBCHANNEL`.
- Coverage signal: enabling both RNDIS and NVSP tracepoints during device add/open, RSS setup, traffic, and receive should show control and packet transitions.
