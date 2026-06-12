# Research: sources/linux/tools/lib/api/fs/tracing_path.h

## Purpose
This public header declares helpers for locating tracefs/debugfs tracing paths and event directories.

## Important APIs/Data Structures
- Includes `<dirent.h>` for `DIR` and `struct dirent`.
- Public functions return mount paths, allocated tracing/event file paths, and directory handles/scans.
- `zput_events_file(ptr)` frees an allocated events path and clears the caller's pointer.
- Declares `tracing_path__strerror_open_tp()` for tracepoint-open diagnostics.

## Control Flow
- No implementation control flow except the `zput_events_file` statement-expression macro.
- Ownership contract is visible in paired `get_*` and `put_*` declarations.

## Dependencies
- Includes `<linux/types.h>` for Linux integer types, although this header mainly uses standard C types.
- Implementation depends on `fs.h` tracefs/debugfs discovery.

## Integration Points
- Installed as `include/api/fs/tracing_path.h` by libapi.
- Consumed by tools that enumerate or open tracepoint event files.

## Risks
- `zput_events_file` uses GNU statement-expression syntax, so it is not strictly ISO C.
- The API exposes raw allocated `char *` ownership; callers must pair with the correct put/free helper.
- `tracing_path_set()` semantics are not obvious from the declaration alone.

## Test/Build Signals
- Header compile tests should include this file from C and ensure `DIR`/`struct dirent` declarations are available.
- Runtime tests belong to `tracing_path.c` and should validate allocation/free ownership and scan behavior.
