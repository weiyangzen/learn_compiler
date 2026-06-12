# Research: sources/linux/include/trace/events/writeback.h

## Purpose
Defines tracepoints for dirty inode, folio writeback, bdi, writeback work, rate limiting, and inode writeback events. The trace system is `writeback`, so generated events appear under the kernel tracing namespace for that system when this header is included through the trace-event generation pipeline.

## Important APIs/Data Structures
The main API surface is the tracepoint macro set: `DEFINE_EVENT` (16), `TRACE_EVENT` (12), `DECLARE_EVENT_CLASS` (8). Event or class names found in the file include `writeback_folio_template`, `writeback_dirty_inode_template`, `inode_foreign_history`, `inode_switch_wbs_queue`, `inode_switch_wbs`, `track_foreign_dirty`, `flush_foreign`, `writeback_write_inode_template`, `writeback_work_class`, `writeback_pages_written`, `writeback_class`, `writeback_bdi_register`, `wbc_class`, `writeback_queue_io`, `global_dirty_state`, `bdi_dirty_ratelimit`, `balance_dirty_pages`, `writeback_sb_inodes_requeue`, plus 2 more. Referenced kernel data structures include `wb_writeback_work`, `folio`, `address_space`, `inode`, `backing_dev_info`, `bdi_writeback`, `writeback_control`, `dirty_throttle_control`, and representative trace entry field types include `char`, `u64`, `pgoff_t`, `unsigned long`, `unsigned int`, `int`, `long`, `dev_t`, `__u16`.

Substantive local helper macros/constants:
- `show_inode_state(state)` = `\`
- `EM(a,b)` = `TRACE_DEFINE_ENUM(a);`
- `EMe(a,b)` = `TRACE_DEFINE_ENUM(a);`
- `WB_WORK_REASON` = `\`
- `EM(a,b)` = `{ a, b },`
- `EMe(a,b)` = `{ a, b }`
- `DEFINE_WRITEBACK_WORK_EVENT(name)` = `\`
- `DEFINE_WRITEBACK_EVENT(name)` = `\`
- `DEFINE_WBC_EVENT(name)` = `\`
- `KBps(x)` = `((x) << (PAGE_SHIFT - 10))`

## Control Flow
This header has no standalone runtime control flow. At compile time, `TRACE_EVENT`, `DECLARE_EVENT_CLASS`, and `DEFINE_EVENT` declarations are repeatedly reinterpreted by the trace stages to build raw event structs, offset helpers, print functions, field metadata, callbacks, and registration objects. At runtime, subsystem instrumentation calls the generated `trace_{event}` helpers; enabled events reserve a trace buffer entry, run `TP_fast_assign`, and format fields with `TP_printk` for tracefs, perf, or BPF consumers.

## Dependencies
Direct includes are `<linux/tracepoint.h>`, `<linux/backing-dev.h>`, `<linux/writeback.h>`, `<trace/define_trace.h>`. The trailing `trace/define_trace.h` include, when present, is the integration trigger that causes this declarative header to instantiate tracepoint objects in exactly one translation unit. Semantic dependencies are the subsystem structures passed through `TP_PROTO`, plus the generic trace-event macro stages under `include/trace/stages`.

## Integration Points
The generated events are consumed by ftrace/tracefs (`events/writeback/...`), perf tracepoint events, eBPF tracepoint programs, and subsystem-specific debugging workflows. Kernel call sites in the associated subsystem depend on the generated prototypes matching `TP_PROTO` and `TP_ARGS`; user-space tooling depends on the emitted format fields and print strings remaining interpretable.

## Risks
Trace event field layout and names are observable ABI-like interfaces for tracing tools, even when the C header itself is internal. Pointer fields, socket or memory-management object lifetimes, enum-to-string helper macros, and conditional event variants can cause misleading traces if arguments are stale or if format strings diverge from assigned fields. Include order is also delicate because trace headers are intentionally included multiple times with different macro definitions.

## Test/Build Signals
Useful signals are successful compilation of kernel objects that include this header, `trace_events` generation without macro-expansion warnings, and boot/runtime checks that the expected `writeback` events appear under tracefs. Focused runtime validation can enable representative events from this header and verify that recorded fields match subsystem activity without TP_printk format errors.
