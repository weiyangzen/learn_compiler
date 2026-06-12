# Research: sources/linux/drivers/nvme/host/trace.h

## Purpose
This header declares and defines NVMe tracepoints for command setup, request completion, asynchronous events, and submission queue head/tail updates.

## Important APIs/data structures
It declares parser helpers implemented in `trace.c`, defines `parse_nvme_cmd()` and `__print_disk_name()` trace formatting helpers, and defines four trace events: `nvme_setup_cmd`, `nvme_complete_rq`, `nvme_async_event`, and `nvme_sq`. The trace payloads capture controller instance, queue id, command id, namespace id, flags, metadata status, command-specific dwords, completion result/status, retries, and disk name where applicable.

## Control flow
When included by the trace build, the `TRACE_EVENT` macros generate tracepoint code. Fast-assign blocks copy request/controller fields and command dwords into trace entries. Print blocks use opcode name helpers, the parser callbacks, and symbolic AER decoding to render readable trace output.

## Dependencies
The header depends on Linux tracepoint infrastructure, `trace_seq`, NVMe core declarations from `nvme.h`, block request fields, and generated trace machinery via `<trace/define_trace.h>`. It sets `TRACE_SYSTEM` to `nvme`, `TRACE_INCLUDE_PATH` to `.`, and `TRACE_INCLUDE_FILE` to `trace`.

## Integration points
NVMe core code can call these tracepoints around command setup, completion, async event processing, and SQ updates. `trace.c` supplies the parser functions referenced in print macros. External GPL modules can use the exported `nvme_sq` tracepoint symbol.

## Risks
Tracepoint structures are ABI-like for tracing users: renaming fields or changing formatting can affect tooling. The fast-assign paths dereference NVMe request and disk data, so they must stay aligned with NVMe request lifetime rules. Adding new command decoders requires matching `cdw10` copy size and parser expectations.

## Test/build signals
Build signals are generated trace headers compiling without duplicate `TRACE_SYSTEM` issues. Runtime signals are visible under ftrace/perf tracepoint listings as `nvme:nvme_setup_cmd`, `nvme:nvme_complete_rq`, `nvme:nvme_async_event`, and `nvme:nvme_sq`, with correct decoded fields when enabled.
