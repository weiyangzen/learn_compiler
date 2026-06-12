# Research: sources/linux/tools/perf/util/strbuf.h

## Purpose

`strbuf.h` declares a growable buffer abstraction used by perf utilities to build strings and byte arrays while preserving C-string termination.

## Important APIs and Data Structures

`struct strbuf` stores allocation size, current length, and buffer pointer. `STRBUF_INIT` initializes a static empty buffer backed by `strbuf_slopbuf`. Public APIs cover lifecycle, capacity, length setting, character/data/string/formatted append, and file reading. Inline helpers include `strbuf_avail()`, `strbuf_setlen()`, and `strbuf_addstr()`.

## Control Flow

Callers initialize or statically create a buffer, append data through helper functions, optionally reserve capacity and fill directly, then call `strbuf_setlen()` to commit direct writes. They release storage with `strbuf_release()` or transfer ownership of the heap buffer with `strbuf_detach()`.

## Dependencies

The header depends on assert, stdarg, stddef, string functions, Linux compiler attributes, and sys/types for `ssize_t`.

## Integration Points

The abstraction is shared by perf code that assembles help text, formatted output fragments, or file contents. Its invariants let callers use `sb->buf` as a valid NUL-terminated string after each successful operation.

## Risks

Direct buffer writes are safe only after `strbuf_grow()` and must be followed by `strbuf_setlen()` with a length below `alloc`. Copying `sb->buf` without detaching violates ownership. `strbuf_setlen()` asserts rather than returning an error when the requested length exceeds allocation.

## Test and Build Signals

Signals include static `STRBUF_INIT` use, direct-fill use, append helpers, detach behavior, release idempotence, and compile-time format checking for `strbuf_addf()`.
