# Research: sources/linux/drivers/greybus/greybus_trace.h

## Purpose

This header defines Greybus tracepoints for messages, operations, connections, bundles, interfaces, modules, and host devices. It provides observability for the core Greybus lifecycle and data path without embedding logging in every hot path.

## Important APIs/Data Structures

- `TRACE_SYSTEM greybus` names the trace subsystem.
- Event classes include `gb_message`, `gb_operation`, `gb_connection`, `gb_bundle`, `gb_interface`, `gb_module`, and `gb_host_device`.
- Event instances include message send/receive/cancel/submit, operation create/destroy/active transitions, connection create/release/get/put/enable/disable, bundle create/add/destroy, interface lifecycle and power-state transitions, module lifecycle, and host-device lifecycle.
- `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE greybus_trace` configure trace generation for this local header.

## Control Flow

The header is included normally by Greybus files that emit trace events. `core.c` defines `CREATE_TRACE_POINTS` before including it, causing tracepoint definitions to be generated once. Other files include it for declarations and call helpers such as `trace_gb_message_send()`, `trace_gb_operation_create()`, or `trace_gb_interface_disable()`.

Each event class extracts stable fields from Greybus runtime structures and formats them through `TP_printk()`. Message events read the wire header. Operation events capture operation ID, CPort, type, flags, active count, waiters, and errno. Topology events capture IDs, state flags, and connection names.

## Dependencies

The file depends on Linux tracepoint infrastructure and Greybus structure definitions available through the compilation units that include it. It forward-declares the main Greybus structs but accesses their fields in trace assignment blocks, so includers must have complete type definitions.

## Integration Points

`hd.c` exports selected host-device and message-submit tracepoints with `EXPORT_TRACEPOINT_SYMBOL_GPL()`. `operation.c`, `interface.c`, `module.c`, `hd.c`, and transports call the generated trace helpers. Userspace tracing tools can consume these events through ftrace/perf tracefs interfaces.

## Risks

Tracepoint field ordering and formatting are part of debugging workflows; accidental changes can break scripts. The `gb_operation` `TP_printk()` argument order appears easy to misread because the format labels `id`, `type`, and `cport_id` must stay aligned with assigned fields. Tracepoints access live object fields, so callers must only trace while referenced objects remain valid.

## Test/Build Signals

Build signal is successful tracepoint generation from the one `CREATE_TRACE_POINTS` include and clean references from other objects. Runtime signal is the presence of `greybus:*` trace events in tracefs and meaningful output during host creation, message submission, operation completion, hotplug, and interface enable/disable cycles.
