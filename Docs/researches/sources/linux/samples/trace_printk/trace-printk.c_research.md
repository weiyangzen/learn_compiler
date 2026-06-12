# Research: sources/linux/samples/trace_printk/trace-printk.c

## Purpose
Exercise `trace_printk` variants for static and dynamic strings in process and IRQ-work contexts.

## Important APIs/Data Structures
Uses global dynamic string pointers, `struct irq_work`, `init_irq_work`, `irq_work_queue`, `irq_work_sync`, and `trace_printk`.

## Control Flow
Module init initializes IRQ work, emits trace_printk calls with static and dynamic strings, queues and synchronizes IRQ work that emits similar calls, then emits formatted trace_printk calls. Exit does nothing.

## Dependencies
Requires trace_printk support and irq_work.

## Integration Points
Targets ftrace's trace_printk buffering and optimized static-string paths.

## Risks
This sample intentionally uses trace_printk, which is for debugging and can affect tracing buffers/performance.

## Test/Build Signals
Builds with `CONFIG_SAMPLE_TRACE_PRINTK`; runtime trace buffer entries confirm operation.
