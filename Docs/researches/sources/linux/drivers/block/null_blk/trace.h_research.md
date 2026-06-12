# Research: sources/linux/drivers/block/null_blk/trace.h

## Purpose
`null_blk/trace.h` defines the tracepoint schema for null block zoned-device tracing. It declares events and the helper macros needed to include them in the kernel tracing infrastructure.

## Important APIs/data structures
- `TRACE_SYSTEM nullb` names the trace subsystem.
- `nullb_trace_disk_name()` is declared here and wrapped by `__print_disk_name(name)` for use in `TP_printk`.
- `__assign_disk_name()` copies a `gendisk` name into a fixed trace entry field.
- `TRACE_EVENT(nullb_zone_op, ...)` records zoned command activity with request op, zone number, and zone condition.
- `TRACE_EVENT(nullb_report_zones, ...)` records zone-reporting operations with the number of zones returned.
- `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` configure trace-header code generation, and `<trace/define_trace.h>` emits the implementation side.

## Control flow
- At compile time, this header expands into tracepoint declarations and, in one translation unit, tracepoint definitions.
- At runtime, call sites in zoned null block code can emit `nullb_zone_op` and `nullb_report_zones` events.
- Each event captures disk identity and request/zone metadata, then formats it for the tracing backend through `TP_printk`.

## Dependencies
- Depends on the Linux tracepoint and trace-sequence APIs.
- Includes `null_blk.h` so event payload generation can inspect `struct nullb` and derive request operations from `struct nullb_cmd`.
- Requires the build system to compile it through the standard tracepoint pattern, which the local Makefile enables via `trace.o`.

## Integration points
- Couples directly to zoned null block behavior: the event set is zone-oriented rather than generic request tracing.
- Consumed by `trace.c` for the disk-name helper and by the kernel’s tracing framework for generated declarations/definitions.
- Build integration depends on the Makefile’s local include path and conditional `trace.o` inclusion.

## Risks
- Tracepoint field definitions must stay aligned with the structures and enums they inspect. API drift in request op handling or zone-condition formatting would break tracing builds or semantics.
- Because this is a generated-header pattern, include-order or path mistakes can be surprisingly fragile.
- The tracepoints are only useful when the zoned code emits them; expanding their use outside zoned support would require build-system reconsideration.

## Test/build signals
- Build signal is successful tracepoint code generation and compilation when `CONFIG_TRACING` and `CONFIG_BLK_DEV_ZONED` are enabled.
- Runtime signal is the availability of `nullb` trace events in tracing tools, with formatted request op, disk name, and zone-condition data.
- There are no direct tests, but broken trace definitions generally fail during kernel build.
