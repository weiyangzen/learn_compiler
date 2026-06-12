# Research: sources/linux/tools/lib/api/fs/tracing_path.c

## Purpose
This file resolves and constructs trace event file paths, preferring tracefs and falling back to debugfs tracing. It also formats user-facing errors for tracepoint open failures.

## Important APIs/Data Structures
- Static `tracing_path[PATH_MAX]`, initialized to `/sys/kernel/tracing`.
- Public path functions: `tracing_path_mount`, `tracing_path_set`, `get_tracing_file`, `put_tracing_file`, `get_events_file`, and `put_events_file`.
- Directory helpers: `tracing_events__opendir()` and `tracing_events__scandir_alphasort()`.
- Error formatter: `tracing_path__strerror_open_tp()`.

## Control Flow
1. `tracing_path_mount()` tries `tracefs__mount()` first and sets the base path directly to that mount.
2. If tracefs is unavailable, it tries `debugfs__mount()` and appends `tracing/`.
3. File constructors allocate strings with `asprintf()` using the current mount path and caller-supplied name.
4. Directory helpers open or scan the `events` directory and release allocated path strings.
5. Error formatting distinguishes missing tracepoints, missing tracefs/debugfs, SDT marker misuse, permissions, and generic errors.

## Dependencies
- `fs.h` filesystem mount helpers for tracefs/debugfs.
- `tracing_path.h` public declarations.
- GNU `asprintf()`, `opendir()`, `scandir()`, `alphasort()`, and `str_error_r()`.
- Linux tracefs/debugfs layout with an `events` directory.

## Integration Points
- Used by perf-style tools opening tracepoint event files.
- Provides allocated path ownership conventions through paired `get_*`/`put_*` functions.
- Error messages reference mount/remount commands for user remediation.

## Risks
- `get_tracing_file()` and `get_events_file()` call `tracing_path_mount()` inside `asprintf()` without checking for `NULL`, so mount failure can be formatted as `(null)` depending on libc behavior.
- `tracing_path_set()` always appends `tracing/`, which is appropriate for debugfs but surprising if caller passes a tracefs mount.
- `tracing_events__opendir()` and `tracing_events__scandir_alphasort()` call `put_events_file()` on strings allocated by `get_tracing_file()`; both are currently `free()`, but naming is inconsistent.
- Static global path is mutable and unsynchronized.

## Test/Build Signals
- Build requires `_GNU_SOURCE` for `asprintf()` and directory APIs.
- Runtime success is a valid tracefs/debugfs mount path and successful open/scan of `events`.
- Tests should cover tracefs preference, debugfs fallback, permission error formatting, SDT marker hints, and absent tracing filesystem behavior.
