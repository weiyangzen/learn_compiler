# Research: sources/linux/arch/x86/include/asm/msr-trace.h

## Purpose
Defines x86 tracepoints for MSR and RDPMC access.

## Important APIs/Data Structures
- `DECLARE_EVENT_CLASS(msr_trace_class, ...)` defines the common event payload of MSR number, value, and failure state.
- `DEFINE_EVENT(..., read_msr)`, `DEFINE_EVENT(..., write_msr)`, and `DEFINE_EVENT(..., rdpmc)` instantiate the actual tracepoints.

## Control Flow
- The trace event payload is assigned in `TP_fast_assign`, then printed as `<msr>, value <val>` with an extra `#GP` suffix when the access failed.

## Dependencies
- Depends on `linux/tracepoint.h` and the trace include/define infrastructure.

## Integration Points
- Consumed by `msr.h`, which calls `do_trace_read_msr()`, `do_trace_write_msr()`, and `do_trace_rdpmc()` when the tracepoints are enabled.

## Risks
- Trace headers are sensitive to include-path and multi-read rules; the custom `TRACE_INCLUDE_FILE` and `TRACE_INCLUDE_PATH` settings have to stay aligned with the build system.
- Tracing low-level MSR accesses can create overhead on hot paths if enabled carelessly.

## Test/Build Signals
- The split between declaration and the final `#include <trace/define_trace.h>` is the standard kernel tracepoint build signal.
- Successful enablement of `read_msr`, `write_msr`, and `rdpmc` tracing is the practical runtime validation.
