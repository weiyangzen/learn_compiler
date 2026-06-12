# Research: sources/linux/drivers/media/platform/raspberrypi/rp1-cfe/cfe-trace.h

## Purpose
This header defines ftrace tracepoints for the RP1 CFE driver. It instruments buffer lifecycle, job scheduling, frame start/end handling, CSI-2 IRQ status, and PiSP FE IRQ status.

## Important APIs/data structures
Trace events include `cfe_return_buffer`, `cfe_buffer_prepare`, `cfe_buffer_queue`, `cfe_csi2_schedule`, `cfe_fe_schedule`, `cfe_buffer_complete`, `cfe_frame_start`, `cfe_frame_end`, `cfe_prepare_next_job`, `csi2_irq`, and `fe_irq`. `DECLARE_EVENT_CLASS(cfe_buffer_template)` shares fields for several buffer events. The header also carries local CSI2 IRQ bit macros for trace formatting.

## Control flow
`cfe.c` defines `CREATE_TRACE_POINTS` before including this header, generating the tracepoint definitions. Other RP1 CFE source files include it to call trace helpers. The final `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` section allows the kernel trace build machinery to locate the header.

## Dependencies
The header depends on `<linux/tracepoint.h>` and `<media/videobuf2-v4l2.h>`. It assumes callers provide valid node IDs, buffer pointers, status registers, and frame counters.

## Integration points
The tracepoints are called from CFE vb2 operations, job preparation, ISR frame handling, CSI-2 ISR handling, and PiSP FE ISR handling. They provide low-overhead observability for multi-node synchronization and interrupt ordering issues.

## Risks
Trace format macros duplicate CSI-2 IRQ bit definitions from `csi2.c`; if the hardware bits change in one place and not the other, traces become misleading. Tracepoints must not dereference invalid buffers, so callers need to emit them only while buffer ownership is clear.

## Test/build signals
Build success with tracepoint generation is the main static signal. Runtime signals include tracefs events under the `cfe` system and meaningful event streams during stream-on, buffer queueing, frame interrupts, and streamoff.
