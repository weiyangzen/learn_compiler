# Research: sources/linux/kernel/trace/trace_events_trigger.c

## Purpose

`trace_events_trigger.c` implements the trace-event `trigger` file semantics. It lets users attach commands to individual trace events so that event hits can toggle tracing, take snapshots, emit stack traces, enable or disable other events, or delegate to histogram triggers registered elsewhere. It also provides the shared parsing, filter, reference-counting, registration, and deferred-free helpers used by trigger command implementations.

## Important APIs/Data Structures

- Global command registry: `trigger_commands` guarded by `trigger_cmd_mutex`; commands are `struct event_command` instances registered by `register_event_command()` and removed by `unregister_event_command()`.
- Trigger runtime state: `struct event_trigger_data` objects live on `trace_event_file.triggers`, contain `cmd_ops`, optional `filter`, `filter_str`, `count`, `private_data`, `ref`, pause state, and named-trigger linkage.
- Deferred freeing: `trigger_data_free_list`, `trigger_kthread`, `trigger_data_free()`, `trigger_kthread_fn()`, and `trigger_data_free_init()` ensure trigger data is freed only after tracepoint users are synchronized.
- Core runtime API: `event_triggers_call()`, `event_triggers_post_call()`, and `__trace_trigger_soft_disabled()` are called from tracepoint/event paths to run pre/post triggers and honor soft-disabled or PID-filtered events.
- Generic helpers: `trigger_data_alloc()`, `event_trigger_parse_num()`, `event_trigger_separate_filter()`, `set_trigger_filter()`, `event_trigger_register()`, `event_trigger_unregister()`, and `update_cond_flag()`.
- Built-in commands: `traceon`, `traceoff`, optional `snapshot`, optional `stacktrace`, `enable_event`, and `disable_event`; histogram command registration is invoked via `register_trigger_hist_enable_disable_cmds()` and `register_trigger_hist_cmd()`.
- Named-trigger support: `named_triggers`, `find_named_trigger()`, `save_named_trigger()`, `del_named_trigger()`, `pause_named_trigger()`, `unpause_named_trigger()`, and `set_named_trigger_data()`.

## Control Flow

At init, `register_trigger_cmds()` registers the built-in event commands. Opening a per-event `trigger` file checks tracefs lockdown; opening with write+truncate removes all registered triggers with each command's `unreg_all` callback. Reads use seq operations to show either available commands or current non-probe trigger instances.

Writes go through `event_trigger_regex_write()`, which copies a PAGE_SIZE-bounded user string, locks `event_mutex`, resolves the `trace_event_file`, and calls `trigger_process_regex()`. That parser splits the command from parameters, strips an optional leading `!`, finds the matching `event_command`, and dispatches to its `parse()` callback.

The generic `event_trigger_parse()` separates optional filters, allocates `event_trigger_data`, handles `!` removal requests, parses count parameters, creates an event filter against the triggering event, temporarily increments the trigger refcount, and delegates registration through `cmd_ops->reg()`. `register_trigger()` enforces one trigger per trigger type on a file, initializes the data, links it with RCU, updates conditional-trigger flags, and enables trigger mode on the source event. Unregistration removes the RCU list entry, decrements trigger-mode enablement, updates flags, and frees via the command-specific `free()` path.

At event-hit time, `event_triggers_call()` walks `file->triggers` under RCU. It skips paused triggers, applies filters when a record is available, immediately invokes normal triggers, and returns trigger-type bits for post triggers. `event_triggers_post_call()` later invokes matching deferred triggers after the event has been committed.

## Dependencies

This file depends on tracing core types from `trace.h`, including `trace_event_file`, `trace_array`, event flags, event filters, `event_command`, and trigger data. It calls tracing core APIs such as `trace_event_enable_disable()`, `find_event_file()`, `trace_event_try_get_ref()`, `trace_event_put_ref()`, `create_event_filter()`, `free_event_filter()`, `tracepoint_synchronize_unregister()`, `tracer_tracing_on/off()`, `tracing_snapshot_instance()`, `tracing_arm_snapshot()`, `tracing_disarm_snapshot()`, and `__trace_stack()`. Kernel infrastructure dependencies include mutexes, RCU lists, low-level lockless lists, kthreads, security lockdown checks, and initcall ordering.

## Integration Points

- Per-event tracefs `trigger` files use `event_trigger_fops`.
- Tracepoint/event emission code calls `trace_trigger_soft_disabled()`, `event_triggers_call()`, and `event_triggers_post_call()` to integrate trigger execution with event filtering and ring-buffer commit order.
- Enable/disable triggers integrate with other `trace_event_file` instances by finding target events and changing `EVENT_FILE_FL_SOFT_DISABLED`.
- Snapshot and stacktrace triggers integrate with tracer snapshot and stacktrace infrastructure when their configs are enabled.
- Histogram triggers are registered by external histogram code through functions invoked from `register_trigger_cmds()`.
- Named triggers provide shared state for trigger families such as synthetic/histogram workflows outside this file.

## Risks

- Lifetime is concurrency-sensitive: trigger data is walked under RCU from tracepoint context and freed asynchronously after `tracepoint_synchronize_unregister()`.
- Registration paths must keep `event_mutex` discipline; missing the lock can race event lists, filters, soft-mode refcounts, or named-trigger state.
- Filter replacement must not free a filter while event-hit code can still dereference it.
- Count-trigger fields are mutated from event context and are not strongly serialized, so semantics tolerate races rather than providing exact multi-CPU counts.
- Boot-time error paths are special: deferred-free behavior changes before the trigger kthread can exist.
- Enable/disable triggers hold target event references; mistakes in failure unwinding can leave soft-mode references or module/event refs unbalanced.

## Test/Build Signals

- Compile coverage depends on `CONFIG_TRACER_SNAPSHOT`, `CONFIG_STACKTRACE`, `CONFIG_HIST_TRIGGERS`, and unwinder options.
- Runtime smoke signals include reading a `trigger` file for `# Available triggers`, writing commands such as `traceon`, `traceoff:count=N if ...`, `stacktrace`, `snapshot`, `enable_event:system:event`, and removing them with `!command`.
- Important negative tests are duplicate trigger type registration (`-EEXIST`), invalid command strings (`-EINVAL`), invalid filters, target event lookup failures, and tracefs lockdown denial.
- Regression checks should watch trigger-mode flag/refcount balance on add/remove/truncate and absence of use-after-free when triggers are removed while events are firing.
