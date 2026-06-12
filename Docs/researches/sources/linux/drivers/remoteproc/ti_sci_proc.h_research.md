# Research: sources/linux/drivers/remoteproc/ti_sci_proc.h

## Purpose

This header provides small helper wrappers for controlling a TI-SCI managed processor from remoteproc drivers. It centralizes parsing of processor IDs and calls into `struct ti_sci_proc_ops` while attaching consistent device-scoped error logging.

## Important APIs/Data Structures

- `struct ti_sci_proc` caches the TI-SCI handle, processor operation table, client device, processor ID, and handover host ID.
- `ti_sci_proc_of_get_tsp()` allocates and initializes a `struct ti_sci_proc` from the `ti,sci-proc-ids` device-tree property.
- `ti_sci_proc_request()` and `ti_sci_proc_release()` request or release ownership of the processor.
- `ti_sci_proc_handover()` transfers ownership to the configured host ID.
- `ti_sci_proc_set_config()`, `ti_sci_proc_set_control()`, and `ti_sci_proc_get_status()` wrap boot-vector, configuration, control, and status operations.

## Control Flow

A client driver first calls `ti_sci_proc_of_get_tsp()` after obtaining a TI-SCI handle. The helper reads two 32-bit values from `ti,sci-proc-ids`, allocates memory with `devm_kzalloc()`, stores the protocol handle and `sci->ops.proc_ops`, and converts the IDs to `u8`.

All runtime helpers are thin inline wrappers. Each invokes the matching TI-SCI processor operation with `tsp->sci` and `tsp->proc_id`; on failure it emits a device error and returns the original error code.

## Dependencies

The file depends on `linux/soc/ti/ti_sci_protocol.h`, managed allocation, OF property parsing through the client device node, Linux error-pointer conventions, and `struct device` logging.

## Integration Points

Remoteproc platform drivers include this header when they need processor-level TI-SCI control in addition to generic device power control. The TI K3 R5F driver uses it for boot configuration, halt/run control, status detection, request/release, and IPC-only mode detection.

## Risks

- `ti,sci-proc-ids` values are read as `u32` and then assigned to `u8`; invalid large values would be silently truncated unless firmware/device-tree validation catches them elsewhere.
- The header assumes `sci` is valid and that `sci->ops.proc_ops` is populated.
- The helpers log every failed call, so callers that also log failures may produce duplicate messages.

## Test/Build Signals

Build signals are straightforward: users must include this only where TI-SCI protocol symbols and OF helpers are available. Runtime validation is visible through successful `request`, `set_config`, `set_control`, and `get_status` calls in client drivers. There are no standalone tests in this header.
