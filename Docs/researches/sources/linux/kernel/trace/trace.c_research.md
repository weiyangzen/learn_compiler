# Research: sources/linux/kernel/trace/trace.c

## Purpose

`trace.c` is the central implementation file for the Linux kernel tracing core. It owns the global tracing instance, per-instance trace arrays, trace ring-buffer allocation and resizing, tracefs/debugfs user interfaces, tracer plugin registration, trace output iteration, event commit helpers, marker writes, boot-time tracing parameters, panic/oops dump support, and late initialization of the tracing filesystem surface.

The file is not a single tracer. It is the framework that lets individual tracers and trace events register elsewhere and then share common buffering, formatting, lifetime, and tracefs controls. Its default global instance is `global_trace`, while dynamically created instances live under tracefs `instances/` and are represented by `struct trace_array`.

## Important APIs and Data Structures

The core instance object is `struct trace_array`, declared in `trace.h` and instantiated here as `global_trace`. This file manages its current tracer, `array_buffer`, optional `snapshot_buffer`, `trace_flags`, tracefs dentries, per-instance tracer option state, CPU masks, pipe-open state, error log, module address deltas, boot/persistent-buffer metadata, and reference count.

`struct array_buffer` wraps a `struct trace_buffer` ring buffer plus per-CPU `struct trace_array_cpu` data. This file allocates it in `allocate_trace_buffer()`, frees it in `free_trace_buffer()`, resets it through `tracing_reset_cpu()`, `tracing_reset_online_cpus()`, and `tracing_reset_all_cpus()`, and resizes it through `__tracing_resize_ring_buffer()` and `tracing_resize_ring_buffer()`.

`struct tracer` is the plugin contract for named tracers. `register_tracer()` validates a tracer, optionally runs startup selftests, adds per-instance option files, links it into `trace_types`, and honors the boot `ftrace=` default tracer. `tracing_set_tracer()` switches a trace array to a named tracer, calling the old tracer's reset path, snapshot arming/disarming as needed, the new tracer's init hook, and branch tracing enablement.

`struct tracers` is this file's per-instance wrapper around a registered `struct tracer`. It stores the tracer pointer plus either shared or per-instance `struct tracer_flags`. `add_tracer()` and `free_tracers()` maintain these lists on each trace array.

`struct trace_iterator` is the read/format state for both static `trace` reads and consuming `trace_pipe` reads. It tracks the selected trace array, current tracer, ring-buffer iterator state, CPU selection, current entry, lost events, formatting buffers, and output flags. `__tracing_open()`, `tracing_open_pipe()`, `trace_find_next_entry_inc()`, `print_trace_line()`, `s_start()`, `s_next()`, and `s_show()` are the main iterator paths.

`struct trace_export` users can register callbacks with `register_ftrace_export()` and unregister with `unregister_ftrace_export()`. Static keys (`trace_function_exports_enabled`, `trace_event_exports_enabled`, and `trace_marker_exports_enabled`) make export dispatch cheap when unused.

Trace option data is exposed in two styles: aggregate string options through `trace_options[]`, `trace_set_options()`, and `tracing_trace_options_write()`, and one-file-per-option controls under `options/` through `trace_options_core_fops` and `trace_options_fops`.

Tracefs file operations are a major API surface. Key file-operation tables include `tracing_fops` for `trace`, `tracing_pipe_fops` for `trace_pipe`, `tracing_buffers_fops` for raw page reads/mmap/splice, `set_tracer_fops` for `current_tracer`, `tracing_cpumask_fops`, `tracing_entries_fops`, `trace_clock_fops`, `rb_simple_fops` for `tracing_on`, marker fops, error-log fops, per-CPU stats fops, and min/max helper fops exported as `trace_min_max_fops`.

The file also defines helper data for specialized surfaces: `trace_eval_map_item` for the optional `eval_map` file, `trace_scratch` and `trace_mod_entry` for persistent boot-buffer address translation, `tracing_log_err` for `error_log`, `ftrace_buffer_info`/`buffer_ref` for raw ring-buffer page reads and splice, and per-CPU temporary buffers for filtered events and user marker copies.

## Control Flow

Boot setup begins with `__setup()` handlers that parse parameters such as `ftrace=`, `ftrace_dump_on_oops`, `traceoff_on_warning`, `trace_instance=`, `trace_options=`, `trace_clock=`, `tp_printk`, `tp_printk_stop_on_boot`, `traceoff_after_boot`, `trace_buf_size=`, and `tracing_thresh=`. These populate initdata buffers or global flags that are consumed later during trace initialization.

Early initialization enters through `early_trace_init()`. It allocates the optional tracepoint-to-printk iterator, enables the printk static key when requested, calls `tracer_alloc_buffers()`, and initializes events. `tracer_alloc_buffers()` performs lockdown checks, allocates CPU masks, initializes trace printk saved-command buffers when needed, installs the ring-buffer CPU hotplug state, allocates the global temporary trigger buffer, allocates `global_trace` buffers, sets the clock, initializes the nop tracer state, registers panic/die notifiers, adds `global_trace` to `ftrace_trace_arrays`, registers `nop_trace`, initializes function tracing, applies boot trace options, and registers snapshot commands.

Normal initialization continues through `trace_init()`, which calls `trace_event_init()` and then `enable_instances()` when boot instances were specified. `enable_instances()` parses the tab-delimited `trace_instance=` records, handles optional flags, persistent-memory mappings, backup-instance copies, read-only VMALLOC-backed instances, early event enablement, and special trace_printk routing.

Tracefs setup is split across initcalls. `trace_eval_init()` creates `trace_init_wq` and queues enum/eval-map sanitization. `tracer_init_tracefs()` runs at `fs_initcall`, initializes trace access locks, verifies tracefs availability, queues or directly runs `tracer_init_tracefs_work_func()`, and initializes the runtime verification interface. The work function initializes event tracefs, creates the top-level global trace files, README, saved command-line files, optional `eval_map` and dynamic ftrace info files, the `instances/` directory, module notifier hooks, and tracer option files.

Reading `trace` uses `tracing_open()` and `__tracing_open()` to allocate a seq-file iterator, start ring-buffer read iterators for either all CPUs or one CPU, optionally pause tracing for `pause-on-trace`, and then traverse entries with `s_start()`, `s_next()`, and `s_show()`. `__find_next_entry()` selects the next event by smallest timestamp across CPUs unless a per-CPU file is being read. `print_trace_line()` dispatches to the current tracer's `print_line()` hook first, then to special printk-only formats, binary/hex/raw formats, or normal event formatting.

Reading `trace_pipe` uses a consuming path. `tracing_open_pipe()` reserves exclusive pipe access per CPU/all-CPU view and increments `tr->trace_ref`, which prevents tracer switching while the pipe is open. `tracing_read_pipe()` waits for data if needed, formats entries into a `trace_seq`, consumes committed events unless a printer requests `TRACE_TYPE_NO_CONSUME`, and handles partial-line overflow. `tracing_splice_read_pipe()` performs the same logical consumption into pipe pages.

Raw buffer access uses `tracing_buffers_fops`. `tracing_buffers_read()` reads ring-buffer sub-buffers into a spare read page and copies raw bytes to user space. `tracing_buffers_splice_read()` splices whole sub-buffer pages through reference-counted pipe buffers. `tracing_buffers_ioctl()` supports `TRACE_MMAP_IOCTL_GET_READER` and a wakeup command, while `tracing_buffers_mmap()` maps ring-buffer pages to user space when the trace array is not backed by persistent memmap or VMALLOC backup storage.

Writing events follows reservation, fill, optional filtering/triggering/exporting, and commit. `trace_event_buffer_lock_reserve()` chooses the main ring buffer, a per-CPU filtered-event temp buffer, or the global `temp_buffer` for trigger-only evaluation. `trace_event_buffer_commit()` evaluates discard triggers, optionally prints tracepoints to printk, dispatches event exports, commits the event, and runs post triggers. `trace_function()` records function trace entries. `trace_buffer_unlock_commit_regs()` commits generic ring-buffer events and then optionally appends kernel and user stacks.

User markers are handled by `tracing_mark_write()` and `tracing_mark_raw_write()`. They open through `tracing_mark_open()`, which maintains a shared per-CPU fault-safe copy buffer. Text markers become `TRACE_PRINT` entries through `write_marker_to_buffer()` and can fire trace-marker triggers or exports. Raw markers become `TRACE_RAW_DATA` entries and are all-or-nothing.

Tracer switching through `tracing_set_tracer()` is serialized by `trace_types_lock`. It expands buffers on first use, looks up an allowed tracer for the trace array, rejects changes while trace pipes are open, disables branch tracing, resets the old tracer, temporarily installs `nop_trace`, synchronizes snapshot state when moving to or from snapshot-using tracers, calls the new tracer's init hook, installs the new tracer, increments its enabled count, and re-enables branch tracing.

Instance lifecycle is managed through `trace_array_create_systems()`, `trace_array_get_by_name()`, `trace_array_destroy()`, and `__remove_instance()`. Creation allocates masks, buffers, ftrace ops, option indexes, event lists, tracer lists, optional system filters, and tracefs directories when tracefs is already active. Removal refuses busy instances, restores trace_printk routing if needed, removes marker-copy membership, disables zeroed flags, resets to nop, tears down events/function files/tracefs/buffers/error logs/options/masks/names, and releases reserved or VMALLOC backing where applicable.

Panic/oops dumping is installed by notifier registration during buffer allocation. `trace_die_panic_handler()` checks `ftrace_dump_on_oops` and calls `ftrace_dump(DUMP_PARAM)` for panic or DIE_OOPS. `ftrace_dump()` serializes concurrent dump requests and dispatches all-CPU, original-CPU, parameter-selected, or no-op modes. `ftrace_dump_one()` turns tracing off, disables buffer writes, formats entries through a static iterator, prints them at `KERN_EMERG`, and avoids user object symbol lookup during panic dumping.

## Dependencies

This file depends heavily on the kernel ring-buffer API from `<linux/ring_buffer.h>` for allocation, reset, resize, timestamping, event reservation, event commit/discard, page reads, splice, mmap, polling, and waiter wakeups.

It depends on internal tracing headers `trace.h` and `trace_output.h` for `struct trace_array`, `struct tracer`, trace flags, event types, printer helpers, snapshot helpers, event-file interfaces, ftrace helpers, and many callbacks implemented in sibling tracing files.

It uses tracefs and debugfs APIs to expose the tracing control plane: `tracefs_create_file()`, `tracefs_create_dir()`, `tracefs_create_instance_dir()`, `tracefs_remove()`, and the deprecated debugfs automount shim when configured.

It integrates with sysctl through `register_sysctl_init()` for `kernel/ftrace_dump_on_oops`, `kernel/traceoff_on_warning`, and `kernel/tracepoint_printk`.

It depends on security lockdown checks (`security_locked_down(LOCKDOWN_TRACEFS)`) for both tracer registration and tracefs open/init paths. Lockdown disables tracing setup and rejects tracefs access in sensitive configurations.

It uses core synchronization primitives throughout: mutexes for tracer/event/error-log/user-buffer state, RCU for export and marker-copy lists, raw spinlocks and arch spinlocks for start/stop and snapshot-sensitive regions, rwsems plus per-CPU mutexes for ring-buffer read serialization, static keys for low-overhead optional paths, atomic variables for wait wakeups and panic-dump serialization, and CPU hotplug setup for ring-buffer preparation.

Configuration dependencies are extensive. Notable guards include `CONFIG_TRACING`, `CONFIG_FUNCTION_TRACER`, `CONFIG_RING_BUFFER`, `CONFIG_TRACER_SNAPSHOT`, `CONFIG_TRACER_MAX_TRACE`, `CONFIG_STACKTRACE`, `CONFIG_USER_STACKTRACE_SUPPORT`, `CONFIG_FTRACE_STARTUP_TEST`, `CONFIG_TRACE_EVAL_MAP_FILE`, `CONFIG_MODULES`, `CONFIG_DYNAMIC_FTRACE`, `CONFIG_FTRACE_SYSCALLS`, `CONFIG_TRACEFS_AUTOMOUNT_DEPRECATED`, `CONFIG_HAVE_UNSTABLE_SCHED_CLOCK`, and architecture-provided trace clocks.

The build linkage is through `sources/linux/kernel/trace/Makefile`, where `trace.o` is built under `CONFIG_TRACING`. The parent `sources/linux/kernel/Makefile` descends into `kernel/trace/` under several tracing-related configs, including `CONFIG_TRACING`, `CONFIG_FUNCTION_TRACER`, `CONFIG_TRACE_CLOCK`, `CONFIG_RING_BUFFER`, `CONFIG_TRACEPOINTS`, and `CONFIG_RETHOOK`.

## Integration Points

Tracefs is the primary user-facing integration point. `init_tracer_tracefs()` creates files such as `available_tracers`, `current_tracer`, `tracing_cpumask`, `trace_options`, `trace`, `trace_pipe`, `buffer_size_kb`, `buffer_total_size_kb`, `trace_clock`, `timestamp_mode`, `buffer_subbuf_size_kb`, per-CPU directories, `free_buffer`, `trace_marker`, `trace_marker_raw`, `buffer_percent`, `syscall_user_buf_size`, `tracing_on`, `snapshot`, `error_log`, and function-filter files.

The tracer plugin subsystem integrates through `register_tracer()`, the `trace_types` list, per-instance `struct tracers` entries, tracer callback hooks (`init`, `reset`, `start`, `stop`, `open`, `close`, `pipe_open`, `pipe_close`, `read`, `splice_read`, `print_header`, `print_line`, `set_flag`, `flag_changed`, `update_thresh`), and option-file generation.

Trace event integration occurs through `trace_event_buffer_lock_reserve()`, `trace_event_buffer_commit()`, event triggers, event filters, event-file lifetime helpers, `trace_event_update_all()`, `event_trace_init()`, `event_trace_add_tracer()`, `event_trace_del_tracer()`, `init_events()`, and `trace_event_init()`.

Function tracing integration appears through `trace_function()`, `ftrace_init_global_array_ops()`, `ftrace_allocate_ftrace_ops()`, `ftrace_init_trace_array()`, `ftrace_init_tracefs()`, `ftrace_create_function_files()`, PID filtering, function probes, branch tracing enable/disable, dynamic ftrace info, and exported access to `trace_get_global_array()` when `CONFIG_FUNCTION_TRACER` is enabled.

The kernel module subsystem integrates through `trace_module_notify()`. Module load/unload updates trace eval maps and persistent-buffer address deltas, allowing previous-boot persistent traces to be decoded against current module load addresses where possible.

The panic and die notifier chains integrate through `trace_panic_notifier` and `trace_die_notifier`, giving tracing an early crash-dump path controlled by `ftrace_dump_on_oops`.

Boot-time integration includes command-line parameters, boot-created trace instances, boot event enablement, persistent memory buffers, snapshot preallocation for nonmapped boot instances, trace clock selection, and late cleanup of unregistered boot tracers.

Export integration is available to other GPL kernel code through `register_ftrace_export()`, `unregister_ftrace_export()`, `tracing_on()`, `tracing_off()`, `tracing_is_on()`, `trace_array_get_by_name()`, `trace_array_put()`, `trace_array_destroy()`, `ftrace_dump()`, `trace_dump_stack()`, `trace_event_buffer_lock_reserve()`, `trace_event_buffer_commit()`, and `trace_handle_return()`.

## Risks

Concurrency is the main risk. The file coordinates live event producers, seq-file readers, consuming pipe readers, raw page readers, mmap users, tracer switching, instance deletion, CPU hotplug, module load/unload, and panic dumping. Lock ordering between `event_mutex`, `trace_types_lock`, trace access locks, RCU, and per-CPU/preemption-disabled sections is central to correctness.

Ring-buffer lifetime and resizing are fragile. `__tracing_resize_ring_buffer()` must stop tracing, resize main and optional snapshot buffers consistently, update per-CPU entry counts, and recover from partial snapshot resize failures. In unrecoverable mismatch cases it deliberately sets `tracing_disabled = 1`.

Snapshot and max-latency tracer interactions are sensitive. `tracing_set_tracer()` must prevent switching into snapshot-using tracers while conditional snapshots are active, synchronize when leaving snapshot tracers, and avoid swapping/freeing buffers under users that are reading snapshots or raw maps.

Trace-pipe consumers block tracer changes through `tr->trace_ref`. Bugs in open/release paths, pipe CPU masks, or early returns could leave instances unable to switch tracers or remove instances.

Formatted trace output can dereference stale pointers. `ignore_event()` and `trace_safe_str()` mitigate unsafe `%s` fields by checking event-local data, static rodata, tracepoint strings, and module core ranges, but event definitions that save transient pointers remain a kernel-read risk.

User marker writes require careful fault handling. `trace_user_fault_read()` copies from user memory while preemption is temporarily enabled and migration disabled, then checks per-CPU context-switch counters to detect buffer corruption. This path is subtle and has explicit retry limits.

Persistent boot buffers carry address-translation risk. `setup_trace_scratch()`, `trace_adjust_address()`, and module delta logic must validate previous-boot metadata, avoid leaking current KASLR details, and fall back when module lists or clocks are invalid.

Panic dumping runs in hostile contexts. `ftrace_dump_one()` uses static buffers, disables tracing, avoids user-object symbol lookup, and touches the NMI watchdog, but it still formats complex trace data while the kernel may already be damaged.

Permission and lockdown behavior is part of the security boundary. Missing `tracing_check_open_get_tr()` use, read-only instance bypasses, or writable tracefs mode mistakes would expose tracing controls unexpectedly.

## Test and Build Signals

Build inclusion is controlled by `CONFIG_TRACING`; `sources/linux/kernel/trace/Makefile` lists `obj-$(CONFIG_TRACING) += trace.o`. The same makefile shows sibling tracing components and optional features that this file calls into, such as `trace_output.o`, `trace_seq.o`, `trace_stat.o`, `trace_printk.o`, `trace_pid.o`, snapshot support, event tracing, dynamic events, ftrace, ring buffer, and selftest objects.

Kconfig signals are in `sources/linux/kernel/trace/Kconfig`. Important options for this file include `TRACING`, `FTRACE`, `RING_BUFFER`, `TRACE_CLOCK`, `FUNCTION_TRACER`, `FUNCTION_GRAPH_TRACER`, `TRACER_SNAPSHOT`, `EVENT_TRACING`, `FTRACE_SYSCALLS`, `TRACE_EVAL_MAP_FILE`, `FTRACE_STARTUP_TEST`, `FTRACE_SELFTEST`, `RING_BUFFER_STARTUP_TEST`, and related tracer options.

Runtime selftest support is built into this file under `CONFIG_FTRACE_STARTUP_TEST`. `register_tracer()` calls `do_run_tracer_selftest()`, and early tracers can be queued in `postponed_selftests` until `init_trace_selftests()` runs at `core_initcall`. A failed selftest removes the tracer from the available tracer list.

`CONFIG_FTRACE_SELFTEST` includes `trace_selftest.c` from this file, explicitly giving selftests access to static functions in `trace.c`.

The ring-buffer and tracing startup paths contain fail signals through `MEM_FAIL()`, `WARN_ON_ONCE()`, `pr_warn()`, and `pr_err()`. Buffer allocation failure keeps `tracing_disabled` set or returns allocation errors; unrecoverable buffer mismatch disables tracing globally.

Tracefs behavior can be smoke-tested through the files this source creates: reading `available_tracers`, switching `current_tracer`, toggling `tracing_on`, writing `trace_marker`, reading `trace` and `trace_pipe`, resizing `buffer_size_kb`, changing `trace_clock`, creating/removing `instances/<name>`, and checking `error_log`.

Crash-dump behavior can be tested only in controlled environments with `ftrace_dump_on_oops` or explicit `ftrace_dump()` callers. The code supports dumping all CPUs, the original CPU, or named instances based on the parameter string.

This research pass did not run a kernel build or boot tests. Signals above are from the inspected source file and directly referenced local Makefile/Kconfig entries.
