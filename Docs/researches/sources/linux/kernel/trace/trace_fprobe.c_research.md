# Research: sources/linux/kernel/trace/trace_fprobe.c

## Purpose

`trace_fprobe.c` implements dynamic fprobe-based tracing events. It creates fentry, fexit, and tracepoint-backed probe events from dyn_event commands, captures requested fetch arguments from ftrace registers or stored entry data, emits events to ftrace/perf, and handles module lifetime for tracepoint probe stubs.

## Important APIs/Data Structures

- `struct trace_fprobe`: dynamic event wrapper containing `struct fprobe`, target symbol string, tracepoint-probe flag, optional `tracepoint_user`, and embedded `struct trace_probe`.
- `struct tracepoint_user`: refcounted object for named tracepoints; stores the `struct tracepoint *`, its name, and list membership under `tracepoint_user_mutex`.
- Dynamic event operations: `trace_fprobe_create()`, `trace_fprobe_show()`, `trace_fprobe_release()`, `trace_fprobe_is_busy()`, and `trace_fprobe_match()`.
- Runtime handlers: `fentry_dispatcher()`, `fexit_dispatcher()`, `trace_fprobe_entry_handler()`, `fentry_trace_func()`, `fexit_trace_func()`, optional `fentry_perf_func()`, and `fexit_perf_func()`.
- Event registration: `register_trace_fprobe_event()`, `register_fprobe_event()`, `unregister_trace_fprobe()`, `enable_trace_fprobe()`, `disable_trace_fprobe()`, and trace-event callback `fprobe_register()`.
- Parsing helpers: `parse_symbol_and_return()` and `trace_fprobe_create_internal()` parse `f`, `f:group/event`, `f ...%return`, and `t` tracepoint probe commands plus fetch arguments.

## Control Flow

Initialization at `core_initcall` registers `trace_fprobe_ops` with dynamic events. With modules enabled, it also registers notifiers so tracepoint users and tracepoint-backed fprobes are updated when modules come and go.

Command creation enters through `trace_fprobe_create()`, which delegates tokenization to `trace_probe_create()` and parsing to `trace_fprobe_create_cb()`. `trace_fprobe_create_internal()` determines whether the command is function or tracepoint backed, derives group/event names when omitted, detects return probes through `%return` or `$retval`, finds tracepoint metadata when possible, expands BTF/meta/dentry fetch arguments, allocates a `trace_fprobe`, parses each fetch argument into trace-probe instructions, configures entry-data capture for return probes when needed, sets print format, and registers the event.

Registration first looks for an existing event with the same group/name. If one exists, the new probe can be appended only if probe type, return/entry mode, tracepoint/function mode, argument types, and argument commands are compatible. Otherwise a new trace event call is registered and the target is verified. The actual fprobe is not necessarily armed until tracing or perf enables the event.

Enablement arrives through `fprobe_register()` under `event_mutex`. For ftrace file enablement, `trace_probe_add_file()` links the event file and sets trace flags; for perf, `TP_FLAG_PROFILE` is set. If this is the first enabled user, `__register_trace_fprobe()` updates fetch args, checks lockdown, and registers either a function fprobe by symbol or a tracepoint-probestub fprobe by IP. Disablement removes the file/profile flag and unregisters fprobes when no users remain.

At probe hit time, dispatchers look at `trace_probe_load_flag()` and call ftrace and/or perf paths. Entry events store the hit IP and fetched args. Return events also store function and return IP, and may use per-entry data captured by `trace_fprobe_entry_handler()`.

## Dependencies

The file depends on fprobe, tracepoint, dynamic-event, trace-probe, fetch-argument, security lockdown, module notifier, ftrace-register, kallsyms, and perf infrastructure. Headers include `trace_dynevent.h`, `trace_probe.h`, `trace_probe_kernel.h`, and `trace_probe_tmpl.h`. It uses `register_fprobe()`, `register_fprobe_ips()`, `unregister_fprobe()`, `fprobe_count_ips_from_filter()`, tracepoint registration APIs, trace-probe event call APIs, and perf trace buffer helpers.

## Integration Points

- Dyn events accept command heads beginning with `f` for function entry/return probes and `t` for tracepoint probes.
- Generated trace events live under default systems `fprobes` or `tracepoints` unless the command supplies a group.
- Tracefs event enable/disable and perf registration both route through `fprobe_register()`.
- Module notifiers keep tracepoint-backed probes coherent when tracepoints appear or disappear with modules.
- Fetch argument parsing integrates with BTF/meta argument expansion and common trace-probe print/field logic.

## Risks

- Tracepoint-backed fprobes have delicate lifetime rules: tracepoint users can exist while `tpoint` is NULL, and module notifiers must register/unregister fprobes in the right order.
- The function target verification is advisory for modules; actual `register_fprobe()` can still fail later.
- Appending probes to an existing event requires strict argument compatibility, or trace output and field definitions diverge.
- Return probes with entry data must stay below `MAX_FPROBE_DATA_SIZE`; entry-data fetch instructions must match later return fetches.
- Probe handlers are NOKPROBE paths and must avoid unsafe recursion, blocking, or faulting behavior.
- Lockdown uses `LOCKDOWN_KPROBES`, so deployments with lockdown enabled may reject registration.

## Test/Build Signals

- Build coverage changes with `CONFIG_PERF_EVENTS`, `CONFIG_MODULES`, `CONFIG_HAVE_FUNCTION_ARG_ACCESS_API`, and trace-probe/BTF support.
- Command tests should cover fentry, fexit via `%return`, fexit inferred by `$retval`, tracepoint probes, explicit group/event names, invalid tracepoint names, too many args, incompatible duplicate events, and duplicate same-probe rejection.
- Runtime tests should enable events through tracefs and perf, verify fprobe registration only while enabled, remove busy events returning `-EBUSY`, and confirm trace output includes function IPs, return IPs, and fetch args.
- Module tests should create tracepoint probes before and after module load, then unload modules and confirm fprobes are unregistered without stale IP use.
