# Research: sources/llvm-project/libc/src/__support/File/file.cpp

## Purpose
Implements the platform-independent buffered `File` stream behavior, including global open-file list management, byte and wide I/O, buffering modes, seeking, flushing, ungetc/ungetwc, mode parsing, and error/eof state updates.

## Important APIs/Data Structures
Definitions include static `File::list_all`, `File::list_lock`, list add/remove/lock helpers, `write_unlocked`, `read_unlocked`, buffering implementations, `seek`, `tell`, `flush_unlocked`, `set_buffer`, `mode_flags`, wide string read/write, and `ungetwc_unlocked`. It relies on `FileIOResult`, `ErrorOr`, `CharacterConverter`, `mbstate`, and platform function pointers stored in `File`.

## Control Flow
Byte I/O first enforces stream orientation, then checks read/write permissions and dispatches by buffer mode: unbuffered, full buffered, or line buffered. Reads consume buffered data before fetching from the platform. Writes may buffer, flush, or directly call `platform_write`. Seek flushes pending writes or adjusts `SEEK_CUR` for unread buffered data before calling `platform_seek`. Wide I/O converts between wide characters and multibyte sequences using the stream conversion state.

## Dependencies
It depends on errno and stdio/wchar macros, `realloc`, `off_t`, placement new, spans, allocation checking, `ErrorOr`, config macros, wchar conversion helpers, `wcrtomb`, and `inline_memcpy`.

## Integration Points
Platform subclasses provide read/write/seek/close callbacks. Stdio functions build on these methods for `fread`, `fwrite`, `fflush`, `fseek`, `ftell`, `ungetc`, wide I/O, and open stream tracking.

## Risks
Manual buffer ownership is delicate: `set_buffer` uses `realloc` for owned buffers but `close` uses `delete` for owned buffers, so allocator pairing deserves scrutiny. `delete buf` is used for arrays allocated with `new uint8_t[size]`. Thread safety relies on callers using locked wrappers except for `_unlocked` APIs. Wide/byte orientation errors must remain consistent with C stream rules. Partial write accounting in buffered paths is subtle.

## Test/Build Signals
Tests should cover all buffering modes, partial reads/writes, EOF/error flags, seek/tell after buffered reads and writes, mode string parsing, ungetc depth, wide orientation and conversion errors, setvbuf ownership cases, open-file list locking, and platform callback error propagation.
