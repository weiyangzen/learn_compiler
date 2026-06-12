# Research: sources/linux/drivers/media/platform/chips-media/coda/trace.h

## Purpose
`trace.h` defines ftrace tracepoints for CODA driver command and buffer activity. It provides low-overhead observability for bitstream command submission/completion and encode/decode/JPEG buffer lifecycles.

## Important APIs/data structures
The file defines `TRACE_SYSTEM coda` and uses `TRACE_EVENT`, `DECLARE_EVENT_CLASS`, and `DEFINE_EVENT`. Events include `coda_bit_run`, `coda_bit_done`, `coda_enc_pic_run`, `coda_enc_pic_done`, `coda_bit_queue`, `coda_dec_pic_run`, `coda_dec_pic_done`, `coda_dec_rot_done`, `coda_jpeg_run`, and `coda_jpeg_done`. Trace payloads capture V4L2 minor number, CODA context index, buffer index, command ID, and bitstream metadata start/end positions masked through the context FIFO.

## Control flow
Driver code calls the generated `trace_coda_*` helpers at important run/done/queue points. The trace framework records the fields declared in each event class and formats them through `TP_printk`. Shared event classes keep encode, decode, rotation, and JPEG buffer tracepoints consistent.

## Dependencies
The file depends on Linux tracepoint infrastructure, videobuf2 V4L2 buffer definitions, and CODA-local types from `coda.h`, including `struct coda_ctx` and `struct coda_buffer_meta`. `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` are set so `trace/define_trace.h` can generate the tracepoint implementation.

## Integration points
This header integrates with the kernel tracing subsystem and CODA driver source files that include it. Users observe events through ftrace/perf tooling rather than through the V4L2 API. The tracepoints expose enough fields to correlate hardware commands, contexts, video devices, and queued bitstream spans.

## Risks
Trace definitions directly dereference context, file-handle, video-device, FIFO, and metadata fields, so callers must only trace with valid live objects. Metadata events tolerate a `NULL` meta in one event class but not in `coda_buf_meta_class`. If the CODA data model changes, these tracepoints can silently become misleading unless payload fields are updated.

## Test/build signals
Build signals include successful tracepoint code generation and no duplicate `TRACE_SYSTEM` conflicts. Runtime signals are the presence of `coda:*` events in tracing output and coherent minor/context/buffer metadata around encode, decode, and JPEG operations.
