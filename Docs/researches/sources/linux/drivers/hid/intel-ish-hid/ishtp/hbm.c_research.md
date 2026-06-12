# Research: sources/linux/drivers/hid/intel-ish-hid/ishtp/hbm.c

## Purpose
Implements ISHTP Host Bus Message protocol state machine, firmware client enumeration, connect/disconnect responses, flow control, DMA HBM transfer handling, fixed-client messages, and suspend/resume notifications.

## Important APIs/data structures
Key exported/internal APIs include `ishtp_hbm_start_wait()`, `ishtp_hbm_start_req()`, `ishtp_hbm_enum_clients_req()`, `ishtp_hbm_cl_flow_control_req()`, connect/disconnect request helpers, `ishtp_hbm_dispatch()`, `bh_hbm_work_fn()`, `recv_hbm()`, `recv_fixed_cl_msg()`, `ishtp_send_suspend()`, `ishtp_send_resume()`, and `ishtp_query_subscribers()`. Uses HBM packet structs from `hbm.h`, `struct ishtp_device`, `struct ishtp_cl`, firmware-client arrays/bitmaps, and DMA HBM descriptors.

## Control flow
Startup sends `HOST_START_REQ`, waits for `HOST_START_RES`, optionally queues firmware loader work, enumerates clients, allocates `fw_clients`, requests each client's properties, then marks the device enabled and creates bus client devices. Connect/disconnect responses update client state and wake waiters. Flow-control requests send HBM credits and update timing/stats. `recv_hbm()` handles flow control in interrupt context, dispatches latency-sensitive messages directly, and queues others to `bh_hbm_work_fn()`. DMA transfer HBMs validate ranges, hand payloads to client receive, and send acknowledgments; DMA ack HBMs release TX slots and resume queued sends. Fixed clients handle system-state and loader messages.

## Dependencies
Depends on ISHTP device/client headers, loader support, bus creation, hardware reset/write/read helpers, workqueues, spinlocks, wait queues, and DMA buffer helpers.

## Integration points
Called from lower-level ISH interrupt receive paths. Drives bus client creation through `ishtp_bus_new_client()`, loader through `work_fw_loader`, DMA through `dma-if.c`, and client send/receive through `client.c`. Suspend/resume notifications are exported for power-management code.

## Risks
Protocol state is strict; unexpected ordering triggers hardware reset. The dispatch path mixes ISR and workqueue handling, so FIFO overflow or out-of-order assumptions can drop HBMs. DMA range checks are crucial because firmware supplies addresses. The source includes duplicate assignment `ishtp_msg = hdr;` and an extra comment terminator before `ishtp_hbm_cl_flow_control_req()`, suggesting compile/style issues in this snapshot.

## Test/build signals
Build should validate HBM structs, loader symbols, and exported suspend/resume APIs. Runtime success is visible through HBM start completion, client enumeration, property reads, bus device creation, DMA enable negotiation, and absence of "unexpected" HBM/reset log messages.
