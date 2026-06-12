# Research: sources/linux/drivers/infiniband/sw/rdmavt/trace.c

## Purpose
`trace.c` is the RDMAVT tracepoint instantiation unit. It defines `CREATE_TRACE_POINTS` and includes `trace.h` so the trace events declared across the RDMAVT trace headers get one concrete definition.

## Important APIs/Data Structures
The file does not define normal functions. Its important interface is the tracepoint provider set included through `trace.h`: RDMAVT misc, QP, TX, MR, CQ, and RC trace systems.

## Control Flow
There is no runtime control flow beyond module load creating tracepoint metadata. The preprocessor flow matters: defining `CREATE_TRACE_POINTS` before including `trace.h` causes `<trace/define_trace.h>` inclusions in the individual trace headers to emit tracepoint definitions rather than only declarations.

## Dependencies
It depends on Linux tracepoint infrastructure and all headers pulled by `trace.h`: `trace_rvt.h`, `trace_qp.h`, `trace_tx.h`, `trace_mr.h`, `trace_cq.h`, and `trace_rc.h`.

## Integration Points
All RDMAVT files that call `trace_rvt_*` symbols rely on this compilation unit to provide the tracepoint definitions. The build system must compile this file once for the module to avoid missing or duplicate trace symbols.

## Risks
The main risk is tracepoint ODR-style duplication or omission: moving `CREATE_TRACE_POINTS` or including trace headers with the wrong `TRACE_INCLUDE_*` settings can break the module build. Trace header path macros must remain compatible with the file layout.

## Test/Build Signals
Build/link success is the primary signal. Runtime signals are visible under ftrace/perf trace event listings for systems such as `rvt_qp`, `rvt_tx`, `rvt_mr`, `rvt_cq`, `rvt_rc`, and `rvt`.
