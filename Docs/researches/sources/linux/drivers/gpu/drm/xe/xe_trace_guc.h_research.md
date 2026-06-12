# Research: sources/linux/drivers/gpu/drm/xe/xe_trace_guc.h

## Purpose
Declares tracepoints for GuC command transport flow control, command transport buffers, and GuC engine activity statistics.

## Important APIs/Data Structures
- `xe_guc_ct_flow_control` event class records head, tail, CTB size, available space, and message length for H2G/G2H flow control.
- `xe_guc_ctb` event class records device, GT ID, action, length, tail, and head for H2G/G2H CTB messages.
- `xe_guc_engine_activity` records metadata and activity counters from `struct engine_activity`.

## Control Flow
The header defines common event classes and then specializes print formats for host-to-GuC and GuC-to-host directions. Engine activity is a standalone `TRACE_EVENT` that snapshots metadata, active ticks, quanta, total active accounting, and CPU timestamp.

## Dependencies
Includes Linux tracepoint/type headers plus `xe_device_types.h`, `xe_guc_exec_queue_types.h`, and `xe_guc_engine_activity_types.h`. Device naming uses `dev_name((xe)->drm.dev)`.

## Integration Points
Generated hooks integrate with GuC CT send/receive logic and engine activity accounting. The trace records provide low-level visibility into GuC mailbox pressure and engine utilization sampling.

## Risks
Flow-control traces expose raw ring positions and action IDs, which are meaningful only when paired with GuC protocol knowledge. Event fields depend on the layout of `struct engine_activity` and must track any changes to that type.

## Test/Build Signals
Build success requires tracepoint macro expansion through `xe_trace_guc.c`. Runtime signal is trace output during GuC CT traffic and engine activity sampling.
