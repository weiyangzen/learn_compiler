# Research: sources/linux/tools/perf/util/strbuf.c

## Purpose

`strbuf.c` implements perf's growable, NUL-terminated byte buffer. It provides allocation, append, formatted append, detach, release, and file-read helpers for building strings with overflow-aware capacity management.

## Important APIs and Data Structures

The public APIs are `strbuf_init()`, `strbuf_release()`, `strbuf_detach()`, `strbuf_grow()`, `strbuf_addch()`, `strbuf_add()`, `strbuf_addf()`, and `strbuf_read()`. The global `strbuf_slopbuf` is the static one-byte backing store used by empty buffers.

## Control Flow

Initialization points empty buffers at `strbuf_slopbuf` and optionally grows them. Append paths call `strbuf_grow()`, copy or format data at `sb->len`, and finish through `strbuf_setlen()` to preserve the trailing NUL invariant. `strbuf_addf()` uses a saved `va_list` to retry after growing. `strbuf_read()` grows by a hint or 8192 bytes, reads until EOF, and rolls back partial state only on read failure.

## Dependencies

The file depends on `strbuf.h`, `cache.h` for `alloc_nr()`, `debug.h`, Linux kernel/string/zalloc helpers, errno, stdio, stdlib, and unistd `read()`.

## Integration Points

This utility supports option help construction in `sort.c` and any perf code that needs dynamically sized string assembly without manually tracking capacity and NUL termination.

## Risks

Callers must not free or realloc `strbuf_slopbuf`; `strbuf_grow()` avoids that by checking `alloc`. `strbuf_detach()` returns NULL for never-grown buffers, so callers expecting an empty string need to handle that. `strbuf_read()` returns early on grow failure without rolling back the appended data from successful reads. Format retry behavior depends on a conforming `vsnprintf()`.

## Test and Build Signals

Signals include append tests for empty and preallocated buffers, large growth and overflow checks, formatted append retry, detach/release lifecycle, read success, read failure rollback, and valgrind or sanitizer checks for ownership.
