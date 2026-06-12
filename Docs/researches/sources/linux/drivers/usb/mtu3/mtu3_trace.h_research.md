# Research: sources/linux/drivers/usb/mtu3/mtu3_trace.h

## Purpose
This header defines the MTU3 tracepoint surface. It records formatted driver logs, USB2/USB3 common interrupt summaries, QMU interrupt status, control setup packets, request lifecycle state, GPD descriptor contents, and endpoint configuration state.

## Important APIs and Data Structures
The trace system is `mtu3`. Events include `mtu3_log`, `mtu3_u3_ltssm_isr`, `mtu3_u2_common_isr`, `mtu3_qmu_isr`, `mtu3_handle_setup`, request events such as `mtu3_alloc_request`, `mtu3_gadget_queue`, and `mtu3_req_complete`, GPD events such as `mtu3_prepare_gpd`, and endpoint events such as `mtu3_gadget_ep_enable`. The event payloads use `struct device`, `struct va_format`, `struct usb_ctrlrequest`, `struct mtu3_request`, `struct mtu3_ep`, and `struct qmu_gpd`.

## Control Flow
The header is included by MTU3 implementation files to get generated `trace_mtu3_*()` call sites. Event classes factor shared layouts for setup packets, requests, GPDs, and endpoints, then `DEFINE_EVENT()` creates specific event names for each lifecycle point. At the end, `TRACE_INCLUDE_PATH`, `TRACE_INCLUDE_FILE`, and `<trace/define_trace.h>` integrate with the kernel tracing generator.

## Dependencies
The header depends on Linux tracepoint APIs, MTU3 core definitions from `mtu3.h`, USB control request fields, endpoint type helpers, and register/flag constants used to decode interrupt and endpoint state.

## Integration Points
`mtu3_qmu.c` uses the QMU and GPD tracepoints. Gadget and endpoint code can use request, setup, and endpoint events. `mtu3_trace.c` is responsible for instantiating these definitions by defining `CREATE_TRACE_POINTS`.

## Risks
Trace event payloads dereference driver objects, so callers must pass valid live objects at trace time. GPD fields are decoded with little-endian conversions and must match the hardware descriptor layout. Changing event fields or names affects userspace tracing scripts that consume the `mtu3` trace system.

## Test and Build Signals
Build signals include trace header generation without duplicate definitions and successful references to all `trace_mtu3_*()` helpers. Runtime signals include readable trace output for QMU done/exception bits, request lengths/status, GPD words, and endpoint flags when the corresponding trace events are enabled.
