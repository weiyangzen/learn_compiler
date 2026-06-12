# Research: sources/linux/kernel/trace/trace_pid.c

## Purpose

This file provides helpers for trace PID filters. It tests whether tasks should be traced, updates PID lists on fork/exit, supports seq_file iteration over PID lists, and parses user writes into replacement PID filters.

## Important APIs and Data Structures

- `trace_find_filtered_pid()` wraps `trace_pid_list_is_set()`.
- `trace_ignore_this_task()` implements include/exclude filter semantics for a task.
- `trace_filter_add_remove_task()` updates a PID list for fork inheritance or task exit.
- `trace_pid_start()`, `trace_pid_next()`, and `trace_pid_show()` are seq_file helpers for listing PIDs, using `pid + 1` as the iterator token so PID 0 can be represented.
- `trace_pid_write()` parses user input into an all-or-nothing replacement `trace_pid_list`.
- `PID_BUF_SIZE` limits one parsed PID token to 127 bytes.

## Control Flow

Filtering first checks an include list: if it exists and the task PID is absent, tracing ignores the task. It then checks an exclude list: if the task PID is present there, tracing also ignores it. Fork/exit updates are conditional: forked children inherit membership only if the parent is already listed, while exit removes the task PID. Reads iterate through set bits in the pid list via first/next helpers. Writes allocate a new PID list, copy existing PIDs if present, parse user tokens with `trace_parser`, add each PID, and only publish the new list through `*new_pid_list` if parsing succeeds; an empty write clears the filter.

## Dependencies

The file depends on trace core PID-list primitives declared in `trace.h`, seq_file APIs, task PIDs, user-buffer parsing through `trace_parser`, and allocation/free helpers for `trace_pid_list`.

## Integration Points

These helpers are used by tracefs PID filter files and tracing paths that need to decide whether a task is visible to a trace instance. Fork/exit integration lets filters track child tasks and clean up exited tasks. Seq helpers are designed to be plugged directly into file operations for filter display.

## Risks

- `trace_pid_write()` is all-or-nothing by design; callers must swap in the returned `new_pid_list` under appropriate locking and free the previous list.
- PID iteration uses `pid + 1` tokens; changing that convention would break representation of PID 0.
- The parser accepts numeric values cast to `pid_t`; callers should rely on lower-level list handling for bounds behavior.

## Test and Build Signals

Runtime tests should cover include-only filters, exclude filters, fork inheritance, exit removal, clearing filters with an empty write, invalid token rejection without modifying the current list, and seq_file display of PID 0 and normal PIDs.
