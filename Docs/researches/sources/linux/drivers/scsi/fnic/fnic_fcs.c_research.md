# Research: sources/linux/drivers/scsi/fnic/fnic_fcs.c

## Purpose

`fnic_fcs.c` handles the fnic Fibre Channel services side of the driver: link events, FIP/FCoE control frames, receive/transmit frame queues, firmware FLOGI registration handoff, remote-port registration with the FC transport, and unload/reset helpers tied to fabric discovery.

## Important APIs/Data Structures

- `fnic_fdls_init()` initializes the embedded `struct fnic_iport_s`, its tport lists, and FDLS discovery state.
- `fnic_fdls_link_status_change()` transitions the iport on link up/down and starts FIP VLAN discovery or non-FIP fabric discovery.
- `fnic_handle_link()`, `fnic_handle_frame()`, and `fnic_handle_fip_frame()` are workqueue handlers for deferred link and frame processing.
- `fnic_rq_cmpl_handler()` services receive CQs and replenishes RQ buffers via `fnic_alloc_rq_frame()`.
- `fnic_send_fcoe_frame()` and `fnic_send_fip_frame()` send discovery/control frames through raw WQ descriptors.
- `fnic_fdls_register_portid()` switches from Ethernet mode toward FC mode by issuing firmware FLOGI registration.
- `fnic_fdls_add_tport()` and `fnic_fdls_remove_tport()` bridge FDLS target objects to SCSI FC `fc_rport` objects.
- `fnic_fcpio_reset()` issues a firmware reset and waits for completion when moving back toward Ethernet mode.

## Control Flow

Link work reads hardware link status and link-down count, serializes with `reset_in_progress`, and handles no-change, flap, up, and down cases. Link-up enters FIP state and sends VLAN discovery when FIP is enabled, otherwise starts fabric discovery. Link-down removes learned MAC filters, runs FIP cleanup, and notifies FDLS that the link is down.

RQ completions decode ENET or FCP receive descriptors, validate FCS/FCoE flags, route FIP frames to `fip_frame_queue`, route FCoE frames to `frame_queue`, and schedule ordered work. Frame work removes queued entries under `fnic_lock`, checks that the adapter is in a stable Ethernet or FC mode, computes the FC header offset, and calls FDLS receive handling. FIP frame work calls the FIP receive parser and frees consumed frames.

Transmit uses `fnic_send_frame()` to DMA-map a frame and post a raw WQ descriptor. `fdls_send_fcoe_frame()` fills Ethernet/FCoE headers and queues frames when the adapter is between Ethernet and FC modes. Once FLOGI registration completes, `fnic_flush_tx()` drains queued frames.

Target-port events are queued as `struct fnic_tport_event_s` and processed by `fnic_tport_event_handler()`, which adds ready tports to the FC transport or removes offlining tports. Reset work serializes host resets across the module-level `reset_fnic_list`.

## Dependencies

The file depends on FDLS helpers declared in `fnic_fdls.h`, FIP parsing/cleanup functions, vNIC RQ/WQ/CQ APIs, SCSI FC transport APIs, DMA mapping, mempools, workqueues, timers, and fnic locks/stat counters.

## Integration Points

`fnic_main.c` allocates the frame pools, initializes work items and queues, enables RQ/WQ hardware, and wires interrupt handlers that call `fnic_rq_cmpl_handler()` and `fnic_wq_cmpl_handler()`. `fnic_scsi.c` provides firmware registration/reset completion handlers and host reset. FDLS code outside this file consumes `fnic_send_fcoe_frame()`, `fnic_send_fip_frame()`, tport operations, and link notifications.

## Risks

Frame processing is sensitive to adapter state transitions; frames are requeued or left queued while not in stable FC/Ethernet mode. Memory ownership differs by queue: receive frames use `frame_recv_pool`, transmit frames use `frame_pool`, and event wrappers use `frame_elem_pool`. Incorrect free paths can leak or double-free frame buffers. Link handling waits for reset completion with a bounded loop, but long reset stalls can skip link processing. `fnic_fcpio_reset()` increments firmware reset timeout stats after the wait path even when completion timing needs careful interpretation.

## Test/Build Signals

Build checks should cover FIP-capable and non-FIP configurations. Runtime signals include successful link-up discovery, VLAN/FIP exchange, FLOGI registration, received FCoE control-frame processing, remote-port add/delete through FC transport, clean module unload with empty frame queues, and stats increments for frame errors under bad descriptor conditions.
