# Research: sources/linux/drivers/interconnect/trace.h

## Purpose
This header defines tracepoints for the Linux interconnect framework's bandwidth-setting path. It gives developers and tracing tools visibility into per-node bandwidth requests and the final return value of a path bandwidth update.

## Important APIs/Data Structures
The file defines two `TRACE_EVENT`s under `TRACE_SYSTEM interconnect`: `icc_set_bw` and `icc_set_bw_end`. `icc_set_bw` captures an `icc_path`, `icc_node`, request index, requested average bandwidth, requested peak bandwidth, and the node's aggregated average and peak bandwidth. `icc_set_bw_end` captures the path and operation return code.

## Control Flow
The header follows the standard Linux tracepoint pattern: include guards allow multi-read through `TRACE_HEADER_MULTI_READ`; event payloads are declared with `TP_PROTO`, `TP_ARGS`, `TP_STRUCT__entry`, `TP_fast_assign`, and `TP_printk`; then `TRACE_INCLUDE_PATH`, `TRACE_INCLUDE_FILE`, and `<trace/define_trace.h>` complete tracepoint generation.

## Dependencies
It depends on `linux/interconnect.h` for `struct icc_path` and `struct icc_node`, and on `linux/tracepoint.h` for tracepoint macros. It assumes each path has a valid `name`, request array, and device pointer for the indexes passed by the interconnect core.

## Integration Points
The file is consumed by the interconnect core implementation that emits `trace_icc_set_bw` and `trace_icc_set_bw_end`. User-space tracing tools can read these events through ftrace/perf/tracefs when enabled.

## Risks
The tracepoint payload dereferences `p->reqs[i].dev` and `p->reqs[0].dev`, so callers must only emit these events for valid paths and request indexes. Trace event field names are part of a developer-facing ABI for tracing workflows, so changes can disrupt scripts.

## Test/Build Signals
Build signals include successful trace event generation through `define_trace.h`. Runtime validation includes enabling interconnect trace events and observing `path`, `dev`, `node`, `avg_bw`, `peak_bw`, aggregated bandwidth, and final `ret` values during interconnect consumer activity.
