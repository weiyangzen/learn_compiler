# Research: sources/linux/kernel/trace/blktrace.c

## Purpose

`blktrace.c` implements block IO tracing support. Under `CONFIG_BLK_DEV_IO_TRACE`, it provides ioctl/sysfs setup, relay/debugfs buffers, ftrace tracer integration, block tracepoint probes, event encoding, cgroup annotation, and human/binary trace output. Under `CONFIG_EVENT_TRACING`, it also exports `blk_fill_rwbs()` for block trace event formatting.

## Important APIs/Data Structures

- Global tracer state: `blk_tr`, `blk_tracer_enabled`, `blktrace_seq`, `running_trace_list`, `running_trace_lock`, `blk_probe_mutex`, and `blk_probes_ref`.
- Tracer options: `blk_classic`, and when block cgroups are enabled, `blk_cgroup` and `blk_cgname`.
- Event record helpers: `record_blktrace_event()`, `record_blktrace_event2()`, `relay_blktrace_event1()`, `relay_blktrace_event2()`, `trace_note()`, and `__blk_add_trace()`.
- Public setup/control APIs: `blk_trace_setup()`, `blk_trace_remove()`, `blk_trace_startstop()`, `blk_trace_ioctl()`, `blk_trace_shutdown()`, `__blk_trace_note_message()`, and `blk_add_driver_data()`.
- Tracepoint callbacks cover request insert/issue/merge/requeue/complete, bio complete/merge/queue/getrq, plug/unplug, split, remap, and zone write-plug/append events.
- Formatting helpers include `fill_rwbs()`, `blk_log_action()`, `blk_log_generic()`, `blk_log_with_error()`, `blk_log_remap()`, `blk_log_*()`, `print_one_line()`, and `blk_trace_synthesize_old_trace()`.
- Ftrace registration objects: `struct tracer blk_tracer`, `struct trace_event trace_blk_event`, and `trace_blk_event_funcs`.
- Sysfs interface: `blk_trace_attr_group` with `enable`, `act_mask`, `pid`, `start_lba`, and `end_lba` attributes.
- `blk_fill_rwbs()` maps request operations and flags into compact RWBS strings for event tracing.

## Control Flow

For ioctl setup, `blk_trace_ioctl()` dispatches `BLKTRACESETUP`, `BLKTRACESETUP2`, compat setup, start, stop, and teardown commands. Setup copies user options, validates buffer counts, locks queue debugfs state, calls `blk_trace_setup_prepare()` to allocate `struct blk_trace`, per-CPU sequence/message buffers, debugfs files, and relay channel, then `blk_trace_setup_finalize()` stores filters, marks setup state, publishes `q->blk_trace` with RCU, and increments the global tracepoint probe reference.

Starting a trace moves state from setup/stopped to running, increments `blktrace_seq`, adds the trace to `running_trace_list`, and emits a timestamp note. Stopping removes it from the running list and flushes relay data. Removing a trace RCU-replaces `q->blk_trace` with NULL, stops, waits for readers, frees relay/debugfs/per-CPU resources, and drops the probe reference. Probe references register block tracepoints on first user and unregister them after the last user.

On each block tracepoint, callbacks obtain `q->blk_trace` under RCU and call `__blk_add_trace()` with sector, size, operation flags, action, error, optional PDU, and optional cgroup ID. `__blk_add_trace()` augments the action with read/write, sync, readahead, metadata, flush, FUA, discard, zone, and cgroup bits, applies action/LBA/PID filters, and then records either into the ftrace ring buffer when the `blk` tracer is active or into the per-CPU relay channel for classic blktrace.

The ftrace path reserves a `TRACE_BLK` event in the tracing ring buffer, uses v1 or v2 record layout, normalizes uninitialized `bt->version == 0` to v2 for sysfs-enabled tracing, records command-line data, and commits the event. The relay path emits process notes when a task has not been noted since the current trace sequence, disables interrupts around relay reservation, increments the per-CPU sequence, and writes v1/v2 records.

At device init, `init_blk_tracer()` registers the trace event and `blk` tracer directly or through `trace_init_wq`. The tracer toggles `blk_tracer_enabled`, controls classic output header/line handling, and registers binary output synthesis for old trace consumers.

The sysfs path under `/sys/block/.../trace` lazily creates a queue trace when attributes other than `enable` are written, lets users set action masks by number or comma-separated names, and removes the trace when `enable` is set to zero.

## Dependencies

- Block layer and request structures from `<linux/blkdev.h>`, `<linux/blktrace_api.h>`, and `../../block/blk.h`.
- Tracepoints from `<trace/events/block.h>` and trace output helpers from `trace_output.h`.
- Relay/debugfs infrastructure for classic blktrace buffers and files.
- Ftrace ring buffer/tracer infrastructure through `trace_buffer_lock_reserve()`, `register_tracer()`, `register_trace_event()`, and trace iterator formatting APIs.
- RCU protects `request_queue->blk_trace`; queue `debugfs_mutex` protects setup/removal.
- Optional cgroup integration under `CONFIG_BLK_CGROUP`.
- Build-time sections depend on `CONFIG_BLK_DEV_IO_TRACE` and `CONFIG_EVENT_TRACING`.

## Integration Points

- Block device ioctls call `blk_trace_ioctl()` for userspace blktrace tooling.
- Block queue teardown calls `blk_trace_shutdown()` to remove active tracing.
- Drivers can call `blk_add_driver_data()` to attach binary driver-specific trace payloads.
- The block tracepoint subsystem calls registered callbacks after `get_probe_ref()` enables probes.
- Ftrace users can select `current_tracer=blk` and read formatted events from tracefs.
- Sysfs users can control queue tracing through the `trace` attribute group.
- Event tracing code uses `blk_fill_rwbs()` to format operation/flag strings in other block trace events.

## Risks

- `q->blk_trace` lifetime depends on RCU replacement plus `synchronize_rcu()` before freeing. Bypassing that sequence risks use-after-free in tracepoint callbacks.
- Relay writes disable interrupts to protect per-CPU reservation; changing that path can corrupt relay buffer records.
- The ftrace path must allocate and record matching v1/v2 layouts. The file explicitly handles `bt->version == 0` from sysfs setup by using v2 to avoid zero-length or mismatched records.
- Tracepoint registration is reference counted globally; imbalance can leave probes registered after all queues stop or unregister while a queue is active.
- LBA, PID, action mask, cgroup, and v1 zone-operation filtering must stay consistent with userspace blktrace expectations.
- Sysfs lazy setup creates a trace object even when only filters are written; error paths must free partially initialized relay/debugfs/per-CPU resources.

## Test/Build Signals

- Build coverage should include `CONFIG_BLK_DEV_IO_TRACE`, `CONFIG_EVENT_TRACING`, `CONFIG_BLOCK=y`, `CONFIG_BLK_CGROUP`, and compat x86_64 variants.
- `device_initcall(init_blk_tracer)` warnings report failure to register block trace events or the `blk` tracer.
- `WARN_ON(ret)` after tracepoint registration catches unexpected registration failures.
- Runtime smoke signals include successful `BLKTRACESETUP/START/STOP/TEARDOWN`, sysfs `trace/enable`, `trace/act_mask` parsing, ftrace `current_tracer=blk`, and valid relay/ftrace output for request, bio, remap, split, plug, and zone events.
- `BUILD_BUG_ON()` checks ensure user setup and v2 record alignment remain compatible with long-aligned accesses.
