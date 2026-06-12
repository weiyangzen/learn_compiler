# Research: sources/linux/include/trace/events/vmscan.h

## Purpose
Defines tracepoints for memory reclaim, slab shrink, LRU isolation, kswapd, throttling, and node reclaim activity. The trace system is `vmscan`, so generated events appear under the kernel tracing namespace for that system when this header is included through the trace-event generation pipeline.

## Important APIs/Data Structures
The main API surface is the tracepoint macro set: `TRACE_EVENT` (14), `DEFINE_EVENT` (7), `DECLARE_EVENT_CLASS` (2). Event or class names found in the file include `mm_vmscan_kswapd_sleep`, `mm_vmscan_kswapd_wake`, `mm_vmscan_wakeup_kswapd`, `mm_vmscan_direct_reclaim_begin_template`, `mm_vmscan_direct_reclaim_end_template`, `mm_shrink_slab_start`, `mm_shrink_slab_end`, `mm_vmscan_lru_isolate`, `mm_vmscan_write_folio`, `mm_vmscan_reclaim_pages`, `mm_vmscan_lru_shrink_inactive`, `mm_vmscan_lru_shrink_active`, `mm_vmscan_node_reclaim_begin`, `mm_vmscan_throttled`, `mm_vmscan_kswapd_reclaim_fail`, `mm_vmscan_kswapd_clear_hopeless`. Referenced kernel data structures include `mem_cgroup`, `shrinker`, `shrink_control`, `folio`, `reclaim_stat`, and representative trace entry field types include `int`, `unsigned long`, `u64`, `struct shrinker *`, `void *`, `long`, `unsigned long long`, `unsigned int`.

Substantive local helper macros/constants:
- `RECLAIM_WB_ANON` = `0x0001u`
- `RECLAIM_WB_FILE` = `0x0002u`
- `RECLAIM_WB_MIXED` = `0x0010u`
- `RECLAIM_WB_SYNC` = `0x0004u`
- `RECLAIM_WB_ASYNC` = `0x0008u`
- `RECLAIM_WB_LRU` = `(RECLAIM_WB_ANON|RECLAIM_WB_FILE)`
- `show_reclaim_flags(flags)` = `\`
- `_VMSCAN_THROTTLE_WRITEBACK` = `(1 << VMSCAN_THROTTLE_WRITEBACK)`
- `_VMSCAN_THROTTLE_ISOLATED` = `(1 << VMSCAN_THROTTLE_ISOLATED)`
- `_VMSCAN_THROTTLE_NOPROGRESS` = `(1 << VMSCAN_THROTTLE_NOPROGRESS)`
- ... 4 additional macro definitions in the same header

## Control Flow
This header has no standalone runtime control flow. At compile time, `TRACE_EVENT`, `DECLARE_EVENT_CLASS`, and `DEFINE_EVENT` declarations are repeatedly reinterpreted by the trace stages to build raw event structs, offset helpers, print functions, field metadata, callbacks, and registration objects. At runtime, subsystem instrumentation calls the generated `trace_{event}` helpers; enabled events reserve a trace buffer entry, run `TP_fast_assign`, and format fields with `TP_printk` for tracefs, perf, or BPF consumers.

## Dependencies
Direct includes are `<linux/types.h>`, `<linux/tracepoint.h>`, `<linux/mm.h>`, `<linux/memcontrol.h>`, `<trace/events/mmflags.h>`, `<trace/define_trace.h>`. The trailing `trace/define_trace.h` include, when present, is the integration trigger that causes this declarative header to instantiate tracepoint objects in exactly one translation unit. Semantic dependencies are the subsystem structures passed through `TP_PROTO`, plus the generic trace-event macro stages under `include/trace/stages`.

## Integration Points
The generated events are consumed by ftrace/tracefs (`events/vmscan/...`), perf tracepoint events, eBPF tracepoint programs, and subsystem-specific debugging workflows. Kernel call sites in the associated subsystem depend on the generated prototypes matching `TP_PROTO` and `TP_ARGS`; user-space tooling depends on the emitted format fields and print strings remaining interpretable.

## Risks
Trace event field layout and names are observable ABI-like interfaces for tracing tools, even when the C header itself is internal. Pointer fields, socket or memory-management object lifetimes, enum-to-string helper macros, and conditional event variants can cause misleading traces if arguments are stale or if format strings diverge from assigned fields. Include order is also delicate because trace headers are intentionally included multiple times with different macro definitions.

## Test/Build Signals
Useful signals are successful compilation of kernel objects that include this header, `trace_events` generation without macro-expansion warnings, and boot/runtime checks that the expected `vmscan` events appear under tracefs. Focused runtime validation can enable representative events from this header and verify that recorded fields match subsystem activity without TP_printk format errors.
