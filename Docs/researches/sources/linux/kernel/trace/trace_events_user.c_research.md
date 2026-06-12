# Research: sources/linux/kernel/trace/trace_events_user.c

## Purpose

`trace_events_user.c` implements the Linux `user_events` tracing ABI. It lets user processes register dynamically described trace events, receive an enable bit in their address space, write event payloads through tracefs, expose the events to ftrace/perf as `trace_event_call`s, and optionally persist events as dynamic events.

## Important APIs/Data Structures

- `struct user_event_group`: per-system namespace containing system names, a registration mutex, hash table, and multi-format ID counter. This file currently uses the single `init_group`.
- `struct user_event`: global event object with registration name, tracepoint, trace event call/class, dynamic event node, field and validator lists, refcount, min payload size, registration flags, and current enabled status.
- `struct user_event_enabler`: per-mm enable-bit tracking record with target user address, bit metadata, compatibility flags, fault/free state bits, and a reference to the event.
- `struct user_event_mm`: referenced but managed here through `current->user_event_mm`; tracks one mm, task count, refcount, global RCU list membership, and enabler list.
- `struct user_event_refs` and `struct user_event_file_info`: per-open-file references mapping write indexes to immutable `user_event` pointers.
- ABI entry points: `user_events_write_core()`, `user_events_ioctl()` with `DIAG_IOCSREG`, `DIAG_IOCSDEL`, and `DIAG_IOCSUNREG`, `user_events_open()`, and `user_events_release()`.
- Dynamic event operations: `user_event_create()`, `user_event_show()`, `user_event_is_busy()`, `user_event_free()`, and `user_event_match()` via `user_event_dops`.
- Trace callbacks: `user_event_reg()`, `user_event_ftrace()`, optional `user_event_perf()`, and `update_enable_bit_for()`.

## Control Flow

Initialization creates a slab cache for async enabler faults, allocates `init_group`, creates tracefs files `user_events_data` and `user_events_status`, registers dynamic-event operations, and installs the `kernel.user_events_max` sysctl.

User registration starts through `DIAG_IOCSREG`. `user_reg_get()` copies and validates the extensible `struct user_reg`, including enable address size, alignment, bit range, flags, and `access_ok()`. The name/field string is copied from user space and parsed by `user_event_parse_cmd()` and `user_event_parse()`. Existing compatible events are looked up by name and field layout; otherwise a new `user_event` is allocated, fields are parsed, a print format is generated, tracepoint/call/class metadata is wired, the call is registered and made visible, and the event is added to the dynamic event table and group hash.

After registration, `user_events_ref_add()` assigns or reuses the per-file write index. `user_event_enabler_create()` creates an enable-bit record for the current mm, writes the current enabled state into user memory, faults the page in synchronously if needed, and links the enabler under `event_mutex`. Fork/clone duplication is handled by `user_event_mm_dup()`, while exit/exec cleanup is handled by `user_event_mm_remove()`.

Event writes go through `write()` or `write_iter()` into `user_events_write_core()`. The first integer in the stream is the write index, resolved under RCU against the file's refs array. The remaining iterator count must satisfy `user->min_size`. If the tracepoint static key is enabled, each registered probe receives a copy of the iterator. `user_event_ftrace()` reserves a trace buffer entry and copies payload bytes without faulting; `user_event_perf()` does the equivalent for perf. Dynamic string/rel loc validators bound-check payload references and require null termination where appropriate.

Enable-state changes arrive through `user_event_reg()`, called by ftrace/perf registration. It registers or unregisters tracepoint probes, holds event refs while probes exist, recomputes `user->status`, and calls `user_event_enabler_update()` so all registered processes see their enable bits updated.

Deletion can happen through `DIAG_IOCSDEL` or dynamic events. Non-persistent events auto-delete when their last ref is dropped, but actual destruction is scheduled to workqueue context to avoid removing trace calls from unsafe registration paths.

## Dependencies

This file depends on tracefs, dynamic events, trace events, tracepoints, perf events when enabled, event mutex locking, RCU, task/mm lifetime hooks, workqueues, user-copy helpers, page pinning, and sysctl registration. It includes `trace_dynevent.h`, `trace_output.h`, and `trace.h`, and calls core tracing APIs including `register_trace_event()`, `trace_add_event_call()`, `trace_remove_event_call()`, `dyn_event_add/remove/register()`, `print_event_fields()`, `trace_event_buffer_reserve()`, `trace_event_buffer_commit()`, `trace_trigger_soft_disabled()`, and perf trace buffer helpers.

## Integration Points

- Tracefs ABI files:
  - `user_events_data`: writable/ioctl file for registration, unregistration, deletion, and event writes.
  - `user_events_status`: readable status report showing active events and whether ftrace/perf/other probes use them.
- Dynamic events: persistent events use the `USER_EVENTS_PREFIX` command path and can be shown, matched, and removed through dyn_event infrastructure.
- Per-task lifetime: `user_event_mm_remove()` and `user_event_mm_dup()` are exported for task mm lifecycle integration.
- Ftrace/perf: event calls expose user events as normal trace events and use tracepoint static keys to communicate enablement back to processes.
- Sysctl: `kernel.user_events_max` bounds total registered events system-wide.

## Risks

- User memory enable-bit writes combine mm refs, mmap locking, page pinning, async fault work, and exit/exec races; ordering around `ENABLE_VAL_FAULTING_BIT` and `ENABLE_VAL_FREEING_BIT` is critical.
- Event lifetime is refcount-heavy. Persistent events intentionally retain a self ref, while non-persistent events auto-delete through delayed work; incorrect locked/unlocked `user_event_put()` use can leak or prematurely free events.
- Payload validation is the main protection for dynamic string/relative data; any field parser or min-size mistake can allow out-of-bounds reads from copied payloads.
- The event name and field parser rejects many malformed strings, but its compatibility behavior for multi-format events and existing-name mismatches is ABI-sensitive.
- `copy_nofault()` may partially copy; callers turn that into `-EFAULT`, so changes must preserve discard behavior for ftrace/perf buffers.
- Permission checks only gate persistent events through `perfmon_capable()`, while tracefs file permissions and lockdown policies are external to this file.

## Test/Build Signals

- Build coverage varies with `CONFIG_PERF_EVENTS`, architecture word size, endianness, and user-events headers.
- Registration tests should cover basic fields, unsigned and struct fields, `char[]`, `__data_loc`, `__rel_loc`, duplicate names with identical/different formats, multi-format events, persistent dynamic events, and `user_events_max`.
- ABI error tests should cover invalid `struct user_reg` sizes, reserved flags, unaligned enable addresses, invalid enable sizes/bits, inaccessible enable addresses, duplicate enable address/bit pairs, short writes, disabled writes returning `-EBADF`, and invalid write indexes.
- Runtime signals include status file `Active`/`Busy` counts, enable bits toggling when ftrace/perf attaches or detaches, fork/exec cleanup, unregister clearing bits, and no leaks after file release.
