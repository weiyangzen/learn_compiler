# Research: sources/linux/include/trace/events/amdxdna.h

## Purpose
This header defines tracepoints for AMD XDNA accelerator driver diagnostics. It captures generic debug points, DRM scheduler job identity, mailbox head/tail movement, and interrupt handling.

## Important APIs/Data Structures
Tracepoints include `amdxdna_debug_point`, `xdna_job`, `mbox_set_tail`, `mbox_set_head`, and `mbox_irq_handle`. The `xdna_mbox_msg` event class stores mailbox name, channel id, opcode, and message id. `xdna_job` reads `struct drm_sched_job` fence context and sequence numbers.

## Control Flow
Call sites pass small diagnostic strings, sequence numbers, scheduler jobs, mailbox channel data, or IRQ numbers. Fast assignments copy strings with `__assign_str()` and snapshot fence/mailbox fields into trace entries before formatted printing.

## Dependencies
It includes `drm/gpu_scheduler.h` and `linux/tracepoint.h`, and depends on DRM scheduler fence fields being valid when the tracepoint is called.

## Integration Points
The AMD XDNA driver can use the generated `amdxdna:*` events to correlate submitted jobs with scheduler fences and mailbox message progress.

## Risks
`xdna_job` dereferences `sched_job->s_fence->finished`; call sites must avoid partially initialized jobs. Free-form string fields are useful but can reduce ABI stability if tooling depends on exact text.

## Test/Build Signals
Useful signals are successful builds with DRM scheduler headers, generated mailbox events sharing a common format, and runtime traces showing matching fence context/seqno and mailbox ids across submit and interrupt paths.
