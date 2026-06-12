# Research: sources/linux/kernel/trace/trace_osnoise.c

## Purpose

This file implements the `osnoise` tracer and, when configured, the `timerlat` tracer. `osnoise` measures interference suffered by a sampling thread from hardware, NMIs, IRQs, softirqs, and other threads. `timerlat` measures timer IRQ and thread wakeup latency using per-CPU hrtimers and optional in-kernel or user-space workloads.

## Important APIs and Data Structures

- `struct osnoise_instance` tracks trace arrays currently running osnoise/timerlat so samples can be written to all active instances.
- `struct osnoise_variables` is per-CPU runtime state for sampling, current workload pid, NMI/IRQ/softirq/thread counters and timestamps, and interrupt-safe accounting.
- `struct timerlat_variables` is per-CPU timerlat state: kthread, hrtimer, period data, tracing state, count, and migration detection.
- `struct osnoise_data` holds runtime configuration such as period, runtime, stop thresholds, timerlat period/alignment, stack threshold, and taint state.
- Trace event callbacks include `trace_osnoise_callback()`, `osnoise_trace_irq_entry()`, `osnoise_trace_irq_exit()`, softirq callbacks, scheduler switch/migration callbacks, and arch weak hooks.
- Sampling workers are `osnoise_main()`/`run_osnoise()` and `timerlat_main()`/`timerlat_irq()`.
- Tracefs controls include `period_us`, `runtime_us`, `stop_tracing_us`, `stop_tracing_total_us`, `cpus`, `options`, `timerlat_period_us`, `timerlat_align_us`, per-CPU `timerlat_fd`, and optional `print_stack`.
- Tracer descriptors are `osnoise_tracer` and `timerlat_tracer`.

## Control Flow

`late_initcall(init_osnoise_tracer)` initializes locks, CPU masks, tracer descriptors, hotplug support, and tracefs files. Starting the first osnoise/timerlat instance resets per-CPU state, hooks IRQ/softirq/scheduler events, enables NMI callbacks, and starts per-CPU kthreads unless configured for user-space timerlat or no osnoise workload. `run_osnoise()` samples local time for the configured runtime, counts gaps above `tracing_thresh`, attributes interference via counters, records an `osnoise_sample`, updates max latency, and optionally stops tracing on threshold violations. `timerlat_irq()` records IRQ-side latency and wakes the timerlat thread; `timerlat_main()` or `timerlat_fd_read()` records thread/user-return latency and schedules the next period. Stopping unregisters the instance; when the last instance stops, the code disables callbacks, stops per-CPU workloads, and unhooks events.

## Dependencies

The implementation depends on kthreads, hrtimers, scheduler and IRQ tracepoints, tracefs, cpumasks, per-CPU data, local clock APIs, RCU, CPU hotplug, and trace core ring-buffer helpers. Optional paths depend on `CONFIG_TIMERLAT_TRACER`, `CONFIG_STACKTRACE`, `CONFIG_PREEMPT_RT`, and x86 local APIC trace vector support. It also depends on `trace/events/osnoise.h`, `trace/events/irq.h`, and `trace/events/sched.h`.

## Integration Points

The tracers integrate with the trace core through `register_tracer()`, with trace output through `TRACE_OSNOISE`, `TRACE_TIMERLAT`, and `TRACE_STACK` records, and with tracefs through the `osnoise/` control directory. They hook kernel instrumentation through IRQ, softirq, scheduler switch, scheduler migration, NMI callbacks, and weak arch-specific registration functions. CPU hotplug callbacks restart or stop per-CPU workloads according to `osnoise_cpumask`.

## Risks

- Time accounting is sensitive to races with interrupts; the `int_counter` retry pattern and taint paths protect against negative durations but are fragile.
- Workload and tracer state are shared across instances; incorrect instance registration/unregistration can leave callbacks active or stop workloads too early.
- User-space timerlat requires strict CPU affinity and migration monitoring; migration causes taint and tracing stop.
- Stop thresholds can disable tracing or panic when `PANIC_ON_STOP` is set, so option parsing and unit conversion must stay exact.
- The scoped source contains local anomalies, including a duplicated comment terminator near `get_int_safe_duration()`, duplicated `if (osnoise_data.stop_tracing)` in `timerlat_irq()`, and an extra brace in the `init_timerlat_stack_tracefs()` stub area; these are build risks in this tree.

## Test and Build Signals

Build should cover plain osnoise, timerlat, stacktrace, PREEMPT_RT, and CPU hotplug configurations. Runtime signals include selecting `current_tracer=osnoise` or `timerlat`, samples appearing with correct headers and counters, tracefs option/cpumask reads and writes, threshold-triggered tracing stop, per-CPU kthread creation and teardown, timerlat IRQ/thread/user-return events, stack dumps when configured, and clean CPU online/offline handling.
