# Research: sources/linux/drivers/scsi/sd_trace.h

## Purpose

This header defines tracepoints for SCSI disk zoned-block-command activity. It is included by `sd_zbc.c` with `CREATE_TRACE_POINTS` so the trace events are instantiated there.

## Important APIs/data structures

- `TRACE_SYSTEM sd` names the trace subsystem.
- `TRACE_EVENT(scsi_prepare_zone_append)` records the SCSI host address, target address, LBA, and write-pointer offset when preparing zone append related work.
- `TRACE_EVENT(scsi_zone_wp_update)` records the SCSI address, request sector, write-pointer offset, and good-byte count when updating zone write-pointer state.
- `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` point the trace generator back to this file.

## Control flow

The header is declarative. When included normally, it provides tracepoint declarations under the include guard. When included with `CREATE_TRACE_POINTS`, the final `trace/define_trace.h` inclusion emits tracepoint definitions.

## Dependencies

It depends on `struct scsi_cmnd`, SCSI host/device addressing fields, `sector_t`, and Linux tracepoint infrastructure. It is tied to `sd_zbc.c`, which includes it after defining `CREATE_TRACE_POINTS`.

## Integration points

The trace events are intended for ZBC paths in the SCSI disk driver and become visible through the kernel tracing infrastructure under the `sd` trace system. They can be used by ftrace/perf tooling to correlate zone write-pointer behavior with SCSI command identity.

## Risks

Tracepoint field formats are ABI-like for tracing users; changing names or types can break scripts. The header must stay compatible with tracepoint multi-read rules and keep `trace/define_trace.h` outside the include guard. Events dereference `cmnd->device` and `cmnd->device->host`, so call sites must only trace initialized SCSI commands.

## Test/build signals

Build signals include successful trace generation when `sd_zbc.c` defines `CREATE_TRACE_POINTS`. Runtime signals include event files appearing under the `sd` tracing subsystem and trace records showing expected host/channel/id/lun plus zone sector and write-pointer data when ZBC paths invoke these tracepoints.
