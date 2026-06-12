# Research: sources/linux/kernel/trace/trace_events.c

## Purpose

`trace_events.c` is the core event-tracing registry and tracefs/eventfs integration layer. It owns global trace event lists, per-trace-array event descriptors, event subsystem directories, event enable/disable operations, boot-time event activation, module event registration, PID filtering for events, event format output, and startup self-tests for the event tracing infrastructure.

The file bridges generated `TRACE_EVENT` metadata (`struct trace_event_call`, event classes, fields, print formats, registration callbacks) into runtime objects (`struct trace_event_file`) that are exposed under tracefs and used by tracepoint probes to reserve ring-buffer records.

## Important APIs and Data Structures

- `DEFINE_MUTEX(event_mutex)` serializes event state changes, event file lists, filter updates reached through tracefs, PID filter list changes, and event directory lifetime.
- `LIST_HEAD(ftrace_events)` is the global list of registered `struct trace_event_call` objects.
- `ftrace_generic_fields` and `ftrace_common_fields` hold synthetic/common filterable fields such as `CPU`, `COMM`, `common_type`, `common_flags`, `common_preempt_count`, and `common_pid`.
- `struct module_string` tracks dynamically allocated field type strings associated with a module so they can be freed when the module unloads.
- `field_cachep` and `file_cachep` are slab caches for `struct ftrace_event_field` and `struct trace_event_file`.
- `trace_find_event_field()` searches event-specific fields first, then generic fields, then common fields. This is a key dependency for event filters.
- `trace_define_field()` and `trace_define_field_ext()` create `struct ftrace_event_field` records with type, name, offset, size, signedness, filter type, array length, and runtime string-test metadata.
- `trace_event_raw_init()` registers the event id with `register_trace_event()` and validates potentially unsafe print format dereferences.
- `trace_event_buffer_reserve()` reserves ring-buffer space for an enabled event, respecting per-instance PID filtering.
- `trace_event_reg()` is the default tracepoint/perf registration callback for trace events.
- `trace_set_clr_event()` and `trace_array_set_clr_event()` provide exported helpers to enable or disable events by system and event name.
- `trace_add_event_call()` and `trace_remove_event_call()` add and remove dynamic event calls while holding the required locks.
- `trace_get_event_file()` and `trace_put_event_file()` provide an exported lookup/reference API for consumers that need a stable `struct trace_event_file`.
- `event_trace_add_tracer()` and `event_trace_del_tracer()` create and remove the event tree for a trace instance.
- `trace_event_init()` performs early memory setup, syscall tracing setup, event registration, and field initialization.

## Control Flow

Initialization starts in `trace_event_init()`. It creates the event field and event file caches, initializes syscall event support, calls `event_trace_enable()` to register built-in event calls from `__start_ftrace_events` to `__stop_ftrace_events`, and defines generic/common fields. `event_trace_enable()` also registers trigger commands, creates early event descriptors for the top trace array, applies `trace_event=` boot parameters, starts `trace_printk` command tracking, and registers dynamic ftrace event commands.

Tracefs setup happens later through `event_trace_init()`. It creates `available_events`, creates the top-level `events` eventfs directory and related files (`set_event`, `show_event_filters`, `show_event_triggers`, `set_event_pid`, `set_event_notrace_pid`, `events/enable`, `header_page`, `header_event`), registers the module notifier, and marks event directories initialized. New trace instances call `event_trace_add_tracer()`, which creates the same top-level files and then adds each registered event directory to the instance.

Event descriptors are created by `trace_create_new_event()`, which allocates `struct trace_event_file`, copies PID-filter state from the trace array, links the file into `tr->events`, initializes trigger lists and soft-mode counters, and stores the owning `trace_event_call` and `trace_array`. `event_create_dir()` then creates the subsystem directory, event directory, and lazily resolved event files such as `format`, `id`, `enable`, `filter`, `trigger`, `hist`, `hist_debug`, and `inject` depending on configuration and event properties.

Enabling/disabling flows through `ftrace_event_write()`, `event_enable_write()`, `system_enable_write()`, `ftrace_set_clr_event()`, or the exported helpers. Matching is handled by `__ftrace_set_clr_event_nolock()` using optional match, subsystem, event, and module selectors. Per-event changes converge on `__ftrace_event_enable_disable()`, which tracks `EVENT_FILE_FL_ENABLED`, `EVENT_FILE_FL_SOFT_DISABLED`, command/TGID recording bits, soft-mode reference counts, and calls the event class registration callback to register or unregister tracepoint probes.

Event format output is served by `trace_format_seq_ops`. The sequence emits the event name, event id, common fields, event-specific fields, and `print_fmt`. Field definitions are generated by `event_define_fields()` from `call->class->fields_array`, including dynamic array and special function-type fields.

Filters are not parsed in this file, but this file exposes the tracefs hooks. `event_filter_write()` calls `apply_event_filter()`, and `subsystem_filter_write()` calls `apply_subsystem_event_filter()`. `show_event_filters` and per-event filter reads call `print_event_filter()` and `print_subsystem_event_filter()`.

PID filtering is configured through `set_event_pid` and `set_event_notrace_pid`. `event_pid_write()` updates RCU-protected pid lists, sets `EVENT_FILE_FL_PID_FILTER` on all files, registers scheduler tracepoint probes if needed, and refreshes per-CPU `ignore_pid` state. The scheduler probes update `ignore_pid` before and after context-switch and wakeup events, and `trace_event_buffer_reserve()` uses that flag to skip events for ignored tasks.

Module support uses a notifier. On module load, `trace_module_add_events()` registers module-provided trace events and adds them to all trace arrays; cached `set_event ... :mod:<module>` requests are applied when the module appears. On module unload, `trace_module_remove_events()` unregisters module events, frees module-owned strings, and resets online CPU buffers to avoid stale records being interpreted with new event ids.

## Dependencies

The file includes Linux core services for workqueues, security lockdown, locking, kthreads, tracefs, user-copy helpers, modules, sorting, allocation, and delays. It also includes scheduler tracepoint declarations and syscall tracing support.

Local dependencies are declared through `trace_output.h` and referenced trace infrastructure symbols such as trace arrays, trace parser helpers, trace pid list helpers, trace event registration, eventfs helpers, ring-buffer helpers, trigger operations, histogram operations, and filter APIs. The source itself shows direct integration with:

- Tracepoint registration and unregistration through `tracepoint_probe_register()` and `tracepoint_probe_unregister()`.
- Ring-buffer writes through `trace_event_buffer_lock_reserve()` and `event_trigger_unlock_commit()`.
- Event filter APIs: `apply_event_filter()`, `apply_subsystem_event_filter()`, `free_event_filter()`, `print_event_filter()`, `print_subsystem_event_filter()`, and `filter_assign_type()`.
- Scheduler tracepoints for PID filtering.
- Module lifecycle notifications under `CONFIG_MODULES`.
- Perf event id exposure and perf registration paths under `CONFIG_PERF_EVENTS`.
- Dynamic ftrace function commands under `CONFIG_DYNAMIC_FTRACE`.

## Integration Points

- Generated `TRACE_EVENT` objects enter through the linker event section during `event_trace_enable()` or through dynamic registration via `trace_add_event_call()`.
- Tracefs users control events through `available_events`, `set_event`, `events/enable`, `<system>/enable`, `<system>/<event>/enable`, `<system>/<event>/filter`, and `<system>/<event>/trigger`.
- Filter parsing and predicate execution are delegated to `trace_events_filter.c`; this file supplies field metadata and file operations.
- Event triggers and hist triggers attach through the per-file `triggers` list and eventfs files.
- Perf consumes event ids and event registration callbacks when enabled.
- Boot parameters `trace_event=` and `trace_trigger=` are parsed here and applied to early event descriptors.
- Module trace events are synchronized with module load/unload and with deferred module-specific enable requests.

## Risks

- Lock ordering is delicate. Many paths require `event_mutex`, `trace_types_lock`, and `trace_event_sem` in specific combinations; dynamic add/remove paths explicitly assert or document required locks.
- `__ftrace_event_enable_disable()` must keep hard enable state, soft-disabled state, buffered-event enablement, command/TGID recording, and tracepoint registration balanced. Incorrect transitions can leak active probes or disable soft-enabled probes prematurely.
- Event removal must synchronize with tracepoint users and RCU-protected filter users. The file uses `tracepoint_synchronize_unregister()` and reference counters to reduce use-after-free risk.
- Module unload can leave old ring-buffer records with event ids that might later be reused. The code resets buffers after module event removal to avoid stale decoding.
- Print format validation is heuristic. `test_event_printk()` catches common unsafe `%p*` dereferences but explicitly is not a malicious-input verifier.
- PID filtering relies on scheduler probes maintaining per-CPU `ignore_pid`; ordering and registration priority are important because tracepoints may fire during context switch and wakeup paths.
- Eventfs lifetime uses reference counts on subsystem dirs and event files. Missing `event_file_get()` or `event_file_put()` balance would affect dynamic event directory lifetime.

## Test and Build Signals

- `CONFIG_EVENT_TRACE_STARTUP_TEST` enables late init self-tests that individually enable trace events, then event subsystems, then all events, while generating representative scheduler, allocation, lock, and workqueue activity.
- With `CONFIG_FUNCTION_TRACER`, the startup test reruns while a function tracer callback emits `TRACE_FN` records.
- `CONFIG_EVENT_TRACE_TEST_SYSCALLS` controls whether syscall trace events are included in the event self-test loop.
- Boot parameters `trace_event=` and `trace_trigger=` are direct runtime test signals because they exercise early event enablement and early trigger installation before tracefs exists.
- Warnings from `test_event_printk()`, failed event directory creation, failed event enable/disable, field definition failures, and module notifier registration failures are explicit diagnostic signals.
- Tracefs read/write behavior for `set_event`, per-event `enable`, subsystem `enable`, per-event `format`, and PID filter files provides functional validation without requiring new source code in this file.
