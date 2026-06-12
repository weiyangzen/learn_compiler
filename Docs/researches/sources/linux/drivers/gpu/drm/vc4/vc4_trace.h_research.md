# Research: sources/linux/drivers/gpu/drm/vc4/vc4_trace.h

## Purpose
Declares VC4 tracepoints for GPU wait, command-list submission, and command-list completion interrupts. These tracepoints give ftrace/perf visibility into wait latencies, submitted CL ranges, and completed sequence numbers.

## Important APIs/Data Structures
- `TRACE_SYSTEM vc4` and `TRACE_INCLUDE_FILE vc4_trace`: tracepoint namespace and generated include naming.
- `TRACE_EVENT(vc4_wait_for_seqno_begin)` / `vc4_wait_for_seqno_end`: records DRM minor index, sequence number, and timeout/end.
- `TRACE_EVENT(vc4_submit_cl_ioctl)`: records ioctl-level bin CL size, shader record size, and BO count.
- `TRACE_EVENT(vc4_submit_cl)`: records render-versus-binner CL, sequence number, and command-list address range.
- `TRACE_EVENT(vc4_bcl_end_irq)` and `TRACE_EVENT(vc4_rcl_end_irq)`: records completed binner/render sequence numbers.

## Control Flow
The header is processed twice by Linux tracepoint infrastructure. Normal includes declare tracepoint prototypes, while `CREATE_TRACE_POINTS` in one C file causes tracepoint definitions to be generated through `<trace/define_trace.h>`.

## Dependencies
- Linux tracepoint headers plus basic types/stringify support.
- `struct drm_device` is expected by tracepoint prototypes; event assignment reads `dev->primary->index`.
- `TRACE_INCLUDE_PATH` points back to `../../drivers/gpu/drm/vc4` for generated trace include resolution.

## Integration Points
- Wait paths call the wait begin/end tracepoints.
- Submit ioctl and queueing paths call CL submission tracepoints.
- IRQ handlers call BCL/RCL completion tracepoints.
- `vc4_trace_points.c` is the single compilation unit that defines storage for these events.

## Risks
- Tracepoint prototypes must stay synchronized with call sites or builds fail.
- `dev->primary` must be valid when tracepoints are emitted.
- Include guard and `TRACE_HEADER_MULTI_READ` pattern must remain intact for trace generation.

## Test/Build Signals
- Build with tracing enabled verifies tracepoint generation and call-site signatures.
- Runtime signals include visible events under the `vc4` trace system with expected fields and formatted output.
