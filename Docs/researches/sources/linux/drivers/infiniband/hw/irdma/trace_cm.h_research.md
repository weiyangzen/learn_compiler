# Research: sources/linux/drivers/infiniband/hw/irdma/trace_cm.h

## Purpose
`trace_cm.h` declares the Linux tracepoints for IRDMA connection-management activity. It captures listener lifecycle, qhash programming, address resolution, MPA negotiation, CM event delivery, CM node state transitions, open errors, and AH lifecycle events.

## Important APIs and Data Structures
The header declares helper formatters implemented in `trace.c`: `print_ip_addr`, `parse_iw_event_type`, `parse_cm_event_type`, and `parse_cm_state`. It defines `TRACE_SYSTEM irdma_cm` and then uses `TRACE_EVENT`, `DECLARE_EVENT_CLASS`, and `DEFINE_EVENT` for tracepoints including `irdma_create_listen`, `irdma_dec_refcnt_listen`, `irdma_find_listener`, `irdma_del_multiple_qhash`, `irdma_negotiate_mpa_v2`, `irdma_listener_tos`, `irdma_dcb_tos`, `irdma_add_mqh_6`, `irdma_add_mqh_4`, `irdma_addr_resolve`, `irdma_send_cm_event`, `irdma_send_cm_event_no_node`, `irdma_create_event`, `irdma_accept`, `irdma_connect`, `irdma_reject`, `irdma_find_node`, `irdma_send_reset`, `irdma_rem_ref_cm_node`, `irdma_cm_event_handler`, `irdma_active_open_err`, `irdma_passive_open_err`, `irdma_cm_free_ah`, and `irdma_create_ah`.

The trace payloads use `struct irdma_device`, `struct irdma_cm_info`, `struct irdma_cm_listener`, `struct irdma_cm_node`, `struct iw_cm_id`, `struct irdma_sc_ah`, dynamic IP address arrays, MAC arrays, ports, VLAN ids, refcounts, state/event enums, acceleration flags, status codes, and caller symbols.

## Control Flow
This header contributes no ordinary runtime functions beyond tracepoint expansion. At compile time, Linux trace macros generate trace call sites and metadata. At runtime, CM code calls generated trace functions; the fast assignment blocks snapshot relevant fields into the trace ring buffer, and `TP_printk` formats those snapshots using the helper string/IP functions.

## Dependencies
It depends on Linux tracepoint and trace sequence headers, `main.h` for IRDMA CM/device structures, Ethernet address helpers, refcount accessors, and the trace include footer `trace/define_trace.h`. The final `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` settings tell the trace generator where to find this header when expanding definitions.

## Integration Points
`trace.h` includes this file, and `trace.c` defines `CREATE_TRACE_POINTS` before including `trace.h` to instantiate the tracepoints. CM implementation files can include `trace.h` and call generated trace functions to instrument connection progress without hand-rolled logging.

## Risks
Tracepoint fast-assign blocks dereference CM objects, so callers must emit traces while those objects are valid. The header copies four `u32` IP words for both IPv4 and IPv6, so helper formatting must interpret the `ipv4` flag consistently. Tracepoint format strings are user-visible diagnostics; enum additions in CM code should be paired with parser updates in `trace.c` to avoid `"Unknown"` output.

## Test/Build Signals
Build signals include successful tracepoint generation with exactly one `CREATE_TRACE_POINTS` translation unit. Runtime signals include events appearing under the `irdma_cm` trace system, correct caller symbol formatting for `%pS`, readable listener/node address output, and no tracepoint crashes during listener teardown, connection acceptance/rejection, reset, or AH cleanup.
