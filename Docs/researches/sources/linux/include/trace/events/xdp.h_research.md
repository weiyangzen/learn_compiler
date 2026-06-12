# Research: sources/linux/include/trace/events/xdp.h

## Purpose
Defines tracepoints for XDP exception, redirect, cpumap/devmap, memory provider, and BPF link attach failures. The trace system is `xdp`, so generated events appear under the kernel tracing namespace for that system when this header is included through the trace-event generation pipeline.

## Important APIs/Data Structures
The main API surface is the tracepoint macro set: `TRACE_EVENT` (8), `DEFINE_EVENT` (2), `DECLARE_EVENT_CLASS` (1). Event or class names found in the file include `xdp_exception`, `xdp_bulk_tx`, `xdp_redirect_template`, `xdp_cpumap_kthread`, `xdp_cpumap_enqueue`, `xdp_devmap_xmit`, `mem_disconnect`, `mem_connect`, `bpf_xdp_link_attach_failed`. Referenced kernel data structures include `net_device`, `bpf_prog`, `_bpf_dtab_netdev`, `xdp_cpumap_stats`, `xdp_mem_allocator`, `xdp_rxq_info`, and representative trace entry field types include `int`, `u32`, `unsigned int`, `const struct xdp_mem_allocator *`, `const void *`, `const struct xdp_rxq_info *`, `msg`.

Substantive local helper macros/constants:
- `__XDP_ACT_MAP(FN)` = `\`
- `__XDP_ACT_TP_FN(x)` = `\`
- `__XDP_ACT_SYM_FN(x)` = `\`
- `__XDP_ACT_SYM_TAB` = `\`
- `__DEVMAP_OBJ_TYPE` = `(empty replacement)`
- `_trace_xdp_redirect(dev, xdp, to)` = `\`
- `_trace_xdp_redirect_err(dev, xdp, to, err)` = `\`
- `_trace_xdp_redirect_map(dev, xdp, to, map_type, map_id, index)` = `\`
- `_trace_xdp_redirect_map_err(dev, xdp, to, map_type, map_id, index, err)` = `\`
- `__MEM_TYPE_MAP(FN)` = `\`
- ... 3 additional macro definitions in the same header

## Control Flow
This header has no standalone runtime control flow. At compile time, `TRACE_EVENT`, `DECLARE_EVENT_CLASS`, and `DEFINE_EVENT` declarations are repeatedly reinterpreted by the trace stages to build raw event structs, offset helpers, print functions, field metadata, callbacks, and registration objects. At runtime, subsystem instrumentation calls the generated `trace_{event}` helpers; enabled events reserve a trace buffer entry, run `TP_fast_assign`, and format fields with `TP_printk` for tracefs, perf, or BPF consumers.

## Dependencies
Direct includes are `<linux/netdevice.h>`, `<linux/filter.h>`, `<linux/tracepoint.h>`, `<linux/bpf.h>`, `<net/xdp.h>`, `<net/xdp_priv.h>`, `<trace/define_trace.h>`. The trailing `trace/define_trace.h` include, when present, is the integration trigger that causes this declarative header to instantiate tracepoint objects in exactly one translation unit. Semantic dependencies are the subsystem structures passed through `TP_PROTO`, plus the generic trace-event macro stages under `include/trace/stages`.

## Integration Points
The generated events are consumed by ftrace/tracefs (`events/xdp/...`), perf tracepoint events, eBPF tracepoint programs, and subsystem-specific debugging workflows. Kernel call sites in the associated subsystem depend on the generated prototypes matching `TP_PROTO` and `TP_ARGS`; user-space tooling depends on the emitted format fields and print strings remaining interpretable.

## Risks
Trace event field layout and names are observable ABI-like interfaces for tracing tools, even when the C header itself is internal. Pointer fields, socket or memory-management object lifetimes, enum-to-string helper macros, and conditional event variants can cause misleading traces if arguments are stale or if format strings diverge from assigned fields. Include order is also delicate because trace headers are intentionally included multiple times with different macro definitions.

## Test/Build Signals
Useful signals are successful compilation of kernel objects that include this header, `trace_events` generation without macro-expansion warnings, and boot/runtime checks that the expected `xdp` events appear under tracefs. Focused runtime validation can enable representative events from this header and verify that recorded fields match subsystem activity without TP_printk format errors.
