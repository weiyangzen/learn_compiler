# Research: sources/linux/tools/perf/scripts/python/check-perf-trace.py

## Purpose

`check-perf-trace.py` is a Python perf script smoke test for Python scripting support, including begin/end hooks, field decoding, context helpers, and unhandled event accounting.

## Important APIs/Data Structures

It imports `Core` and `perf_trace_context`. `unhandled` is an `autodict` counter. Handlers include `trace_begin`, `trace_end`, `irq__softirq_entry`, `kmem__kmalloc`, `trace_unhandled`, `print_header`, `print_uncommon`, and `print_unhandled`.

## Control Flow

Perf calls event handlers by `subsystem__event` name. Handlers print event headers, decode uncommon common fields through context helpers, decode symbolic or flag fields, and update unhandled counts. `trace_end()` prints unhandled summaries.

## Dependencies

It depends on `PERF_EXEC_PATH` to locate `Perf-Trace-Util/lib/Perf/Trace`, plus the `perf_trace_context` Python extension.

## Integration Points

The script validates the Python `perf script` handler ABI, generated field metadata helpers, and C extension context bridge.

## Risks

Handler signatures must match current tracepoint fields. Missing `HAVE_LIBTRACEEVENT` support or missing Python extension functions breaks `print_uncommon()`.

## Test/Build Signals

Run with perf data containing softirq and kmalloc events; expected output shows decoded vectors, GFP flags, and common context fields.
