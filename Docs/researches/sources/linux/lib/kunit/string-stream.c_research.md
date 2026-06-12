# Research: sources/linux/lib/kunit/string-stream.c

## Purpose
This file implements KUnit string streams: a fragment-list-backed string builder used for assertion messages, logs, and other formatted test output.

## Important APIs/Data Structures
- `struct string_stream_fragment` stores one allocated formatted string and list node.
- `string_stream_vadd()` and `string_stream_add()` append formatted fragments, optionally appending a newline.
- `string_stream_get_string()` concatenates all fragments into one allocated buffer.
- `string_stream_clear()`, `string_stream_destroy()`, `alloc_string_stream()`, `kunit_alloc_string_stream()`, and `kunit_free_string_stream()` manage lifetime.

## Control Flow
- Adding first measures formatted length with `vsnprintf(NULL, 0, ...)`, allocates a fragment, formats into it, optionally appends a newline, and appends to the fragment list under a spinlock.
- Clearing walks the list safely under lock, deletes each node, and resets the stream length.
- Getting a string allocates `length + 1`, then concatenates every fragment while holding the stream lock.
- KUnit-managed allocation registers a cleanup action that destroys the stream unless explicitly released.

## Dependencies
- Includes KUnit static-stub/test headers, Linux list/slab helpers, and `string-stream.h`.
- Depends on KUnit action APIs for managed streams and on spinlocks for fragment list synchronization.

## Integration Points
- Used by KUnit core logging and assertion paths in `test.c` and by string-stream self-tests.
- Integrates with static-stub hooks so tests can redirect `string_stream_destroy()`.

## Risks
- `string_stream_append()` passes existing content as a format string to `string_stream_add()`, so callers must avoid untrusted percent sequences in appended content.
- Length accounting must match newline insertion exactly or `string_stream_get_string()` can truncate or overrun expectations.
- Destroy paths must tolerate `ERR_PTR` and NULL because allocation helpers return error pointers.

## Test/Build Signals
- Build signal: KUnit core links string stream helpers.
- Runtime signal: `string-stream-test.c` passes content, cleanup, append, and newline-mode tests.
