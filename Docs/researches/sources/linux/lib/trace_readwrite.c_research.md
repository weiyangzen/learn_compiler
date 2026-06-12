# Research: sources/linux/lib/trace_readwrite.c

## Purpose
This file defines helper functions and tracepoint exports for MMIO read/write tracing when `CONFIG_TRACE_MMIO_ACCESS` is enabled.

## Important APIs/Data Structures
The exported helpers are `log_write_mmio()`, `log_post_write_mmio()`, `log_read_mmio()`, and `log_post_read_mmio()`. They emit `rwmmio_write`, `rwmmio_post_write`, `rwmmio_read`, and `rwmmio_post_read` trace events declared through `trace/events/rwmmio.h`.

## Control Flow
With tracing enabled, each helper receives MMIO value/width/address plus caller addresses and immediately calls the corresponding generated `trace_rwmmio_*()` function. The tracepoint symbols are exported with `EXPORT_TRACEPOINT_SYMBOL_GPL()`.

## Dependencies
The file depends on ftrace/tracepoint generation, MMIO address annotations from `linux/io.h`, module exports, and `CONFIG_TRACE_MMIO_ACCESS`.

## Integration Points
Architecture or IO accessor instrumentation can call these helpers around MMIO operations. Trace consumers subscribe to the exported rwmmio tracepoints.

## Risks
The helpers run in low-level IO paths, so argument ordering and minimal overhead matter. When the config is disabled, the helper definitions are not emitted from this file.

## Test/Build Signals
Build success under `CONFIG_TRACE_MMIO_ACCESS` confirms tracepoint generation and symbol exports work. Runtime signals are observable rwmmio events containing caller, width, address, and value data.
