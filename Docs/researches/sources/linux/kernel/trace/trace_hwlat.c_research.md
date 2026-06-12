# Research: sources/linux/kernel/trace/trace_hwlat.c

## Purpose

`trace_hwlat.c` implements the `"hwlat"` tracer, a hardware/firmware latency detector. It intentionally runs sampling kthreads with interrupts disabled for configured intervals, looks for discontinuities in local trace-clock readings, records samples above `tracing_thresh`, and supports single-thread, round-robin, or per-CPU sampling modes.

## Important APIs/Data Structures

- Global tracer state: `hwlat_trace`, `hwlat_busy`, `save_tracing_thresh`, `last_tracing_thresh`, and `trace_hwlat_callback_enabled`.
- `struct hwlat_data`: mutex-protected sample window, sample width, thread mode, and atomic sample count.
- `struct hwlat_kthread_data`: per-thread/per-CPU kthread pointer plus NMI timestamp/count accounting.
- `struct hwlat_sample`: sample record with sequence number, inner and outer durations, wall timestamp, NMI time/count, and threshold-hit count.
- Runtime functions: `get_sample()`, `kthread_fn()`, `trace_hwlat_sample()`, and exported callback `trace_hwlat_callback()`.
- Thread management: `start_single_kthread()`, `stop_single_kthread()`, `move_to_next_cpu()`, `start_per_cpu_kthreads()`, `stop_per_cpu_kthreads()`, `start_cpu_kthread()`, and `stop_cpu_kthread()`.
- Tracefs controls: `hwlat_detector/window`, `hwlat_detector/width`, and `hwlat_detector/mode`.

## Control Flow

Tracer initialization registers the `"hwlat"` tracer, initializes CPU hotplug support when configured, and creates tracefs controls. When the tracer is selected, `hwlat_tracer_init()` rejects concurrent instances, stores the trace array, resets counters and max latency, saves the previous `tracing_thresh`, installs the default threshold if needed, starts sampling if tracing is already on, and marks the tracer busy.

The sampling kthread loops until stopped. In round-robin mode it migrates to the next allowed CPU from `tracing_cpumask`. It disables local interrupts, runs `get_sample()`, reenables interrupts, then sleeps for `sample_window - sample_width` converted to milliseconds with a minimum 1 ms delay.

`get_sample()` repeatedly reads `trace_clock_local()` within the active sample width. It checks both inner deltas between consecutive reads and outer-loop deltas between the previous end and next start. Samples over `tracing_thresh` are counted; the maximum inner/outer latency is recorded into a `TRACE_HWLAT` ring-buffer event, and `tr->max_latency` is updated with fs notification.

Mode writes stop the tracer if busy, update `hwlat_data.thread_mode`, and restart using the new mode. Per-CPU mode starts one `hwlatd/%u` thread per online allowed CPU and uses CPU hotplug callbacks to start/stop threads as CPUs come and go.

Reset stops the sampling threads, remembers the current threshold as `last_tracing_thresh`, restores the previous `tracing_thresh`, and clears busy state.

## Dependencies

This file depends on trace arrays, trace buffers, tracefs, kthreads, CPU masks, CPU hotplug, local IRQ control, trace clocks, scheduler clock behavior, and trace min/max file helpers. It uses `trace_buffer_lock_reserve()`, `trace_buffer_unlock_commit_nostack()`, `trace_array_printk_buf()`, `latency_fsnotify()`, `trace_min_max_fops`, `register_tracer()`, `kthread_create()`, `kthread_run_on_cpu()`, `kthread_stop()`, and cpuhp setup when hotplug is enabled.

## Integration Points

- The `"hwlat"` tracer plugs into the tracer framework through `hwlat_tracer`.
- Samples are emitted as `TRACE_HWLAT` records consumed by generic tracing output code elsewhere.
- `tracing_thresh` controls the latency threshold in nanoseconds externally, while this file converts it to microseconds internally.
- `tr->tracing_cpumask` controls which CPUs can run sampling threads.
- NMI code can call `trace_hwlat_callback()` when `trace_hwlat_callback_enabled` is true to account for NMI time and counts during samples.
- Tracefs `hwlat_detector` files allow users to tune mode/window/width.

## Risks

- The tracer intentionally creates latency by disabling interrupts; it is unsafe for production low-latency workloads.
- Only one active instance is allowed via `hwlat_busy`, despite `allow_instances = true`; concurrent selection returns `-EBUSY`.
- Round-robin mode switches to `none` if the kthread affinity no longer matches the saved mask.
- Threshold units are mixed: `tracing_thresh` is nanoseconds, sample width/window are microseconds, and sleep is milliseconds.
- NMI timing uses `trace_clock_local()` only when generic sched clock is not enabled; NMI accounting can be partial depending on platform.
- Hotplug work, trace type locks, CPU masks, and per-CPU thread pointers must stay synchronized to avoid orphaned sampling threads.

## Test/Build Signals

- Build coverage varies with `CONFIG_HOTPLUG_CPU` and platform sched-clock behavior.
- Runtime smoke tests should select `hwlat`, verify `hwlat_detector/mode` lists `[round-robin]` by default, switch among `none`, `round-robin`, and `per-cpu`, and read/write `window` and `width` with min/max constraints.
- Sampling tests should lower `tracing_thresh` enough to produce `TRACE_HWLAT` records and confirm sequence count, duration, outer duration, and max latency update.
- CPU-mask and hotplug tests should verify per-CPU threads follow `tracing_cpumask` and stop on CPU offline or tracer reset.
