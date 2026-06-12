# Research: sources/linux/drivers/gpu/drm/xe/xe_trace.h

## Purpose
Defines the main `TRACE_SYSTEM xe` tracepoint surface for core Xe driver events: TLB invalidation fences, execution queues, scheduler jobs/messages, hardware fences, MMIO register accesses, power-management runtime transitions, EU stall reads, and exec-queue job-count saturation.

## Important APIs/Data Structures
- Trace event classes: `xe_tlb_inval_fence`, `xe_exec_queue`, `xe_exec_queue_multi_queue`, `xe_sched_job`, `xe_sched_msg`, `xe_hw_fence`, and `xe_pm_runtime`.
- Concrete events include `xe_exec_queue_create`, `xe_sched_job_run`, `xe_hw_fence_signal`, `xe_reg_rw`, `xe_pm_runtime_get`, `xe_eu_stall_data_read`, and `xe_exec_queue_reach_max_job_count`.
- Device-name helpers derive printable device IDs from `xe_device`, `xe_tile`, `xe_gt`, and `xe_exec_queue`.

## Control Flow
Consumers include this header through tracepoint macros; the header records fields in `TP_fast_assign()` and formats them in `TP_printk()`. Event classes factor common fields, while `DEFINE_EVENT` entries create lifecycle-specific events without duplicating payload definitions.

## Dependencies
Relies on Linux tracepoint infrastructure and Xe scheduler, execution queue, GT, GuC execution queue, TLB invalidation, and VM types. It reads live object fields such as queue class, logical mask, GuC ID/state, fence sequence numbers, scheduler job fence error, and MMIO register values.

## Integration Points
The header is instantiated through `TRACE_INCLUDE_PATH`, `TRACE_INCLUDE_FILE`, and `<trace/define_trace.h>`. It provides event names used by ftrace/perf and by Xe code paths that call `trace_xe_*()` hooks around queue scheduling, fence signaling, register reads/writes, runtime PM, and TLB invalidation.

## Risks
Tracepoints dereference nested Xe objects, so callers must pass initialized and still-live structures. Payload fields must remain compatible with the included type definitions. Changing event names or field layouts can break trace tooling even when kernel code still builds.

## Test/Build Signals
Build success requires the trace header to be included once with `CREATE_TRACE_POINTS` elsewhere and all referenced fields/types to match current Xe structures. Runtime signal comes from enabling the `xe:*` trace events and confirming expected queue, fence, PM, and MMIO records appear.
