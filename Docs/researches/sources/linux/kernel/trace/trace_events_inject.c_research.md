# Research: sources/linux/kernel/trace/trace_events_inject.c

## Purpose
`trace_events_inject.c` implements write-only trace event injection for an event's tracefs `inject` file. It accepts user text describing field assignments, constructs a synthetic raw event record matching the target event layout, and commits that record into the tracing ring buffer.

## Important APIs and Data Structures
- `event_inject_fops` exposes `.open`, `.write`, `.read`, and `.release` operations for the injection file. Reads are rejected with `-EPERM`.
- `event_inject_write()` is the tracefs write entry point. It copies and trims user input, resolves the current `trace_event_file`, parses the record, injects it, and frees temporary storage.
- `parse_entry()` allocates and populates a raw event entry from a sequence of `field=value` assignments.
- `parse_field()` parses a single assignment, resolves the field through `trace_find_event_field()`, validates number versus string syntax, and returns the parsed value or string pointer.
- `trace_alloc_entry()` and `trace_get_entry_size()` compute and initialize a minimal event record, including default empty dynamic string location fields.
- `trace_inject_entry()` reserves space with `trace_event_buffer_reserve()`, copies the prepared record, and commits it.

## Control Flow
A user write smaller than one page enters `event_inject_write()`. The buffer is copied with `memdup_user_nul()`, trimmed, and processed under `event_mutex` after `event_file_file()` resolves the event file. `parse_entry()` allocates the base event record, initializes common trace metadata with `tracing_generic_entry_update()`, then loops over assignments until `parse_field()` stops returning a positive consumed length.

For numeric fields, `parse_field()` rejects string fields, accepts decimal or base-detected values including hex, uses signed or unsigned conversion based on field metadata, and returns the byte offset consumed. For quoted strings, it accepts escaped quotes, requires the destination field to be string-like, stores a pointer into the temporary input buffer, and NUL-terminates the quoted text in place.

`parse_entry()` rejects function fields, then writes values according to field size for numeric fields. Static strings are copied into the fixed event field. Dynamic and relative dynamic strings grow the entry with `krealloc()`, copy the string into the appended payload, and encode length/location in the field's `u32` item. Other pointer-style string fields are set to a fixed placeholder string rather than to the user-provided pointer. On success, the resulting byte length is passed to `trace_inject_entry()`, which commits the raw record into the ring buffer.

## Dependencies
This file depends on core tracing internals from `trace.h`, event file lookup, `event_mutex`, `trace_event_call`, `ftrace_event_field`, field classification helpers such as `is_string_field()` and `is_function_field()`, filter string types, generic trace entry initialization, and trace event buffer reservation/commit helpers. It also uses standard kernel memory, ctype, RCU scheduler read locking, and string conversion helpers.

## Integration Points
- Provides the file operations used by event tracefs injection nodes.
- Injected records use the same `trace_event_file` and `trace_event_call` metadata as real events, so downstream trace output, filters, and consumers see a normal event payload.
- Uses the event's field list from `trace_get_fields()` and field lookup from `trace_find_event_field()` to stay aligned with generated trace event layouts.
- Commits through `trace_event_buffer_reserve()`/`trace_event_buffer_commit()`, integrating with the normal tracing ring buffer rather than a separate injection queue.

## Risks
- The parser intentionally mutates the copied user buffer by inserting NUL terminators; later code relies on string pointers remaining valid until the entry is fully built.
- Entry sizing is layout-sensitive. Dynamic string injection appends payload and rewrites `__data_loc` or relative data locations; mistakes can produce unreadable records.
- Pointer-style string fields cannot safely reference user input after write completion, so the code substitutes `INJECT_STRING`. Consumers expecting the original text will not get it for those field types.
- Numeric writes silently truncate through casts for 1-, 2-, and 4-byte fields after conversion. That matches raw field storage but can surprise tests expecting range checking.
- Only records smaller than `PAGE_SIZE` are accepted, and malformed whitespace, field names, quotes, or unsupported field sizes fail the whole write.

## Test/Build Signals
- Build coverage depends on trace event injection support and tracefs event file setup.
- Useful tests write numeric fields of sizes 1, 2, 4, and 8, signed negative values, hex values, static strings, dynamic strings, relative dynamic strings, and rejected function fields.
- Validate malformed input: unknown field, missing `=`, string into numeric field, number into string field, unterminated quote, oversized string, unsupported field size, and writes at or above `PAGE_SIZE`.
- Runtime validation should read the trace buffer after injection and confirm common event metadata, field payloads, dynamic string locations, and return count semantics from `event_inject_write()`.
