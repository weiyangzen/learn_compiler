# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/debug/src/ia_css_debug.c

## Purpose
This large file provides runtime diagnostics for the AtomISP CSS subsystem: trace logging, format/string conversion, FIFO and SP debug dumps, binary/frame/stream/pipe configuration dumps, debug-mode DMA controls, Graphviz pipeline graph output, trace buffer dumping, and SP/ISP program-counter dumping.

## Important APIs/data structures
Public APIs include `ia_css_debug_dtrace()`, trace-level setters/getters, FIFO dump functions, `ia_css_debug_binary_print()`, `ia_css_debug_frame_print()`, `ia_css_debug_print_sp_debug_state()`, SP debug/sleep/wakeup helpers, ISP parameter/binary dumps, debug-mode DMA enable/disable, pipe graph dump functions, stream/pipe config dump functions, `ia_css_debug_dump_trace()`, and `ia_css_debug_pc_dump()`. Static lookup tables map queue IDs, pipe IDs, stream formats, and frame formats to strings.

## Control flow
Trace calls check the current level and forward formatted output to the platform debug channel. Dump functions read relevant hardware/SP/ISP state, translate enum values to names, and emit structured text. Pipe graph dumping emits prologue, per-stage nodes/edges/frames, optional raw-copy nodes, and epilogue. Trace dump iterates trace cores and buffers; PC dump samples processor PCs repeatedly.

## Dependencies
It depends on many CSS internals: binary/frame/stream/pipeline types, SP/ISP/HRT accessors, FIFO monitor state, DMA IDs, GDC constants, debug internal macros, and buffer/queue identifiers.

## Integration points
Other runtime modules call debug trace macros/functions during frame, pipeline, IFMTR, ISYS, and queue operations. The pipeline graph dump integrates with pipeline stage/frame structures and CSS binary metadata.

## Risks
Because this file reads live device/SP/ISP state, stale addresses or stopped hardware can produce misleading dumps. String conversion defaults must stay in sync with enum growth. Static buffers used for DOT IDs and ring-buffer text are shared and not concurrency-safe.

## Test/build signals
Build coverage should catch enum/table drift and missing hardware accessor declarations. Practical validation is debug smoke testing: enable trace levels, dump frame/binary/stream configs, generate a pipeline graph, dump SP trace/PC data, and confirm no invalid memory access when hardware is idle or stopped.
