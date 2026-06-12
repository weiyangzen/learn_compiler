# Research: sources/linux/kernel/trace/trace_boot.c

## Purpose
`trace_boot.c` initializes ftrace from bootconfig data under the `ftrace` tree. It configures the global trace array and named instances during early boot: options, clocks, buffers, cpumasks, event enablement, event filters/actions/histograms, kprobe/synthetic events, ftrace filters, tracers, and snapshots.

## Important APIs/Data Structures
- `trace_boot_init()` is registered with `core_initcall_sync`.
- `trace_boot_init_one_instance()` applies options, event setup, event enablement, and tracer setup to one `struct trace_array`.
- `trace_boot_set_instance_options()` handles `options`, `tracing_on`, `trace_clock`, `buffer_size`, and `cpumask`.
- `trace_boot_init_events()` and `trace_boot_init_one_event()` handle `event.GROUP.EVENT` configuration.
- `trace_boot_add_kprobe_event()` and `trace_boot_add_synth_event()` create dynamic boot-time events when configured.
- Histogram support composes trigger strings with helpers such as `trace_boot_compose_hist_cmd()`.

## Control Flow
At core init, `trace_boot_init()` finds the bootconfig `ftrace` node and the top trace array. It configures the top array, then walks `ftrace.instance.*` to create or get named trace arrays and configure each. Event-specific setup first creates kprobe or synthetic events when requested, then looks up the target event file under `event_mutex`, applies filters, actions, histogram triggers, and finally enables the event. Tracer setup applies dynamic ftrace filters before selecting the requested tracer and optionally allocating a snapshot buffer. After boot tracing is installed, tracing selftests are disabled with the reason `running boot-time tracing`.

## Dependencies
The file depends on bootconfig/XBC APIs, ftrace trace arrays, event tracing, dynamic ftrace, kprobe event command generation, synthetic event command generation, histogram triggers, cpumasks, tracefs options, and initcall ordering.

## Integration Points
- Consumes bootconfig keys under `ftrace` and `ftrace.instance.INSTANCE`.
- Uses dynamic event builders for kprobe and synthetic event definitions.
- Uses event filter and trigger APIs for per-event filter/action/hist setup.
- Calls trace-array operations from `trace.h`, including `tracing_set_clock()`, `tracing_resize_ring_buffer()`, `tracing_set_tracer()`, and `trace_array_get_by_name()`.

## Risks
- Command buffers are capped at `MAX_BUF_LEN` 256; long filters, histograms, or probe definitions fail with logged errors.
- Many features are config-gated; unsupported kprobe, synthetic, hist trigger, or dynamic ftrace settings log errors or no-op.
- Event enablement is intentionally delayed until after filters/actions are applied; changing this order could record unintended events.
- Boot-time errors are logged but generally do not abort boot, so misconfiguration can silently reduce tracing coverage except for kernel logs.

## Test/Build Signals
- Build with `CONFIG_BOOT_CONFIG`, `CONFIG_EVENT_TRACING`, `CONFIG_KPROBE_EVENTS`, `CONFIG_SYNTH_EVENTS`, `CONFIG_HIST_TRIGGERS`, and `CONFIG_DYNAMIC_FTRACE` to cover the full file.
- Boot tests should provide ftrace bootconfig for the global array and a named instance, then verify tracefs options, selected tracer, filters, enabled events, hist triggers, and snapshots.
- Negative tests should cover overlong strings, missing events, unsupported config options, and invalid cpumasks.
