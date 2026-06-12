# Research: sources/gcc/zlib/zlib.h

## Purpose
`zlib.h` is the public API contract for the zlib compression library. It defines the stable stream structures, constants, callback types, and entry points for in-memory deflate/inflate, gzip file access, checksum helpers, and version/compatibility glue. Almost all of the file is descriptive API documentation rather than executable logic.

## Important APIs/Data Structures
`z_stream` is the central mutable stream state with input/output pointers, counters, allocator hooks, an opaque internal state pointer, and status fields such as `msg`, `data_type`, and `adler`.
`gz_header` carries optional gzip metadata such as timestamps, OS code, extra fields, file name, and comments.
`alloc_func` and `free_func` let callers override memory management.
The header defines the core symbolic constants used by the rest of zlib: flush modes (`Z_NO_FLUSH` through `Z_TREES`), status/error codes (`Z_OK`, `Z_STREAM_END`, `Z_DATA_ERROR`, and others), compression levels, strategies, and the `Z_DEFLATED` method identifier.
The public function surface is grouped into stream APIs (`deflate*`, `inflate*`, `inflateBack*`), convenience buffer APIs (`compress*`, `uncompress*`), gzip file APIs (`gz*`), and checksum APIs (`adler32*`, `crc32*`).

## Control Flow
This header itself does not execute code. Its main control-flow role is to define the call protocols used by implementations: callers initialize a `z_stream`, invoke an init function, repeatedly call `deflate()` or `inflate()` while maintaining `next_*` and `avail_*`, and terminate with `deflateEnd()` or `inflateEnd()`. The macro wrappers `deflateInit`, `inflateInit`, `deflateInit2`, `inflateInit2`, and `inflateBackInit` route calls through underscored entry points that receive `ZLIB_VERSION` and `sizeof(z_stream)` for ABI validation.

## Dependencies
The header includes `zconf.h` for platform configuration, type aliases, visibility/calling-convention macros, and large-file feature toggles. It depends on C or C++ compilation mode for `extern "C"` handling and conditionally exposes Windows wide-path support and 64-bit offset aliases based on preprocessor configuration.

## Integration Points
`sources/gcc/zlib/zutil.h` and `sources/gcc/zlib/zutil.c` build directly on this contract by reusing the error codes, allocator hooks, and exported helper declarations.
Downstream zlib implementation units are expected to populate `internal_state` and implement every declared entry point.
Applications integrate through `z_stream`, custom allocators, and the `gzFile` opaque handle.

## Risks
The header is intentionally broad and macro-heavy, so ABI drift is a real risk: changing field layout, type sizes, or wrapper macros would break callers.
The `gzgetc` macro exposes part of `gzFile_s`; misuse of those fields by applications would couple them to an intentionally unstable internal representation.
Many APIs rely on strict caller discipline around buffer sizing and state transitions, so incorrect use can surface as `Z_BUF_ERROR`, `Z_STREAM_ERROR`, or data corruption without compile-time protection.

## Test/Build Signals
`ZLIB_VERSION`, `ZLIB_VERNUM`, and the init wrapper macros provide explicit build-time and runtime compatibility checks.
`zlibCompileFlags()` exposes the compiled feature matrix, including pointer sizes, debug mode, optional gzip support, and formatting-function variants.
The header documents the expected success and error returns for each API, which doubles as the behavioral test oracle for implementation files.
