# Research: sources/linux/kernel/trace/trace_kprobe.c

## Purpose

This file implements dynamic kprobe and kretprobe trace events. It parses user and boot-time probe definitions, registers kprobe-backed trace events, routes probe hits to tracefs/perf/BPF consumers, exposes `kprobe_events` and `kprobe_profile`, and runs optional startup selftests.

## Important APIs and Data Structures

- `struct trace_kprobe` combines `dyn_event`, `kretprobe`/`kprobe`, per-CPU hit counters, an optional symbol string, and a `struct trace_probe`.
- `trace_kprobe_ops` is the dynamic-event operation table for create, show, busy, free, and match.
- Creation APIs include `trace_kprobe_create()`, `trace_kprobe_create_internal()`, `create_or_delete_trace_kprobe()`, and exported command builders `kprobe_event_cmd_init()`, `__kprobe_event_gen_cmd_start()`, `__kprobe_event_add_fields()`, and `kprobe_event_delete()`.
- Registration helpers include `register_trace_kprobe()`, `append_trace_kprobe()`, `__register_trace_kprobe()`, `unregister_trace_kprobe()`, `register_kprobe_event()`, and `unregister_kprobe_event()`.
- Event enablement flows through `enable_trace_kprobe()`, `disable_trace_kprobe()`, `kprobe_register()`, and trace-probe file/profile flags.
- Probe hit handlers are `kprobe_dispatcher()`, `kretprobe_dispatcher()`, `kprobe_trace_func()`, `kretprobe_trace_func()`, and perf variants under `CONFIG_PERF_EVENTS`.
- Fetch and print support uses `process_fetch_insn()`, `print_kprobe_event()`, `print_kretprobe_event()`, and field definition helpers.
- Tracefs interfaces are backed by `kprobe_events_ops` and `kprobe_profile_ops`.

## Control Flow

Early setup registers dynamic-event operations at `core_initcall(init_kprobe_trace_early)` and, with modules enabled, installs a module notifier for deferred module probes. Tracefs setup at `fs_initcall(init_kprobe_trace)` creates `kprobe_events` and `kprobe_profile`, then consumes `kprobe_event=` boot commands if present. A create command is parsed into probe type, event/group name, address or symbol plus offset, maxactive, and fetch arguments; the code validates ambiguous symbols, expands BTF/meta/dentry arguments, allocates a `trace_kprobe`, sets print formats, registers the trace event call, and registers the underlying kprobe unless the target module is not loaded yet. Enabling an event attaches trace files or perf profile state and enables every sibling kprobe. On a probe hit, the dispatcher increments per-CPU hit counts and sends data to trace buffers, perf, and BPF as configured. Deletion refuses busy enabled events, unregisters kprobes and trace event calls, removes the dynamic event, and frees state.

## Dependencies

The file depends on the dynamic event core, trace probe parser/runtime (`trace_probe.h`, `trace_probe_kernel.h`, `trace_probe_tmpl.h`), kprobes/kretprobes, kallsyms, module notifiers, lockdown/security checks, BPF and perf hooks when configured, and the self-test target declaration. It is sensitive to `CONFIG_MODULES`, `CONFIG_DYNAMIC_FTRACE`, `CONFIG_KPROBE_EVENTS_ON_NOTRACE`, `CONFIG_PERF_EVENTS`, and `CONFIG_FTRACE_STARTUP_TEST`.

## Integration Points

User-facing integration is through tracefs `kprobe_events` and `kprobe_profile`, boot parameter `kprobe_event=`, the dynamic-event API, and exported in-kernel command builder helpers. Event integration uses `trace_probe_register_event_call()`, trace event class `.reg`, tracefs event files, perf event registration, BPF probe info via `bpf_get_kprobe_info()`, and local perf probes through `create_local_trace_kprobe()`/`destroy_local_trace_kprobe()`. Module integration re-registers module-qualified probes when matching modules enter `MODULE_STATE_COMING`.

## Risks

- Probe creation must reject ambiguous, invalid, notrace, and bad-boundary targets; relaxing validation can crash instrumented code or produce unusable events.
- Enabled or externally referenced dynamic events cannot be deleted safely; the busy checks protect tracefs and perf consumers.
- Kretprobe entry data and fetch-argument sizing must match the print and field definitions, or recorded events can be malformed.
- Deferred module probes intentionally accept some `-ENOENT` cases, so users may see events that only become active after module load.
- The scoped source contains several duplicated lines/braces in this local tree, including an extra closing brace after `free_trace_kprobe()`, repeated `if (ret == -ENOENT...)`, duplicated `kmemdup()`, duplicated print text in `print_kretprobe_event()`, and duplicated `call->class->reg` assignment; these are build or behavior risks in the checked source.

## Test and Build Signals

Build coverage should include kprobe events with and without modules, perf events, dynamic ftrace notrace filtering, and startup selftests. Runtime signals include successful writes to `kprobe_events`, correct reads from `kprobe_events` and `kprobe_profile`, probe hit count increments, trace output for entry and return probes, perf/BPF probe attachment, boot-time `kprobe_event=` creation, and selftest output from `kprobe_trace_self_tests_init()`.
