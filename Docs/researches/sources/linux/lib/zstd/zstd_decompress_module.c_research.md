# Research: sources/linux/lib/zstd/zstd_decompress_module.c

## Purpose

`zstd_decompress_module.c` provides the Linux kernel wrapper API for Zstd decompression. It exports error helpers, decompression context creation/freeing, dictionary creation/freeing, one-shot decompression, streaming decompression, frame-size discovery, and frame-header parsing.

## Important APIs and Data Structures

- Error helpers: `zstd_is_error()`, `zstd_get_error_code()`, and `zstd_get_error_name()`.
- Context helpers: `zstd_dctx_workspace_bound()`, `zstd_create_dctx_advanced()`, `zstd_free_dctx()`, and `zstd_init_dctx()`.
- Dictionary helpers: `zstd_create_ddict_byreference()` and `zstd_free_ddict()`.
- Decompression operations: `zstd_decompress_dctx()`, `zstd_decompress_using_ddict()`, `zstd_dstream_workspace_bound()`, `zstd_init_dstream()`, `zstd_reset_dstream()`, and `zstd_decompress_stream()`.
- Frame helpers: `zstd_find_frame_compressed_size()` and `zstd_get_frame_header()`.

## Control Flow

Wrapper functions are thin adapters around upstream `ZSTD_*` calls. Static initialization functions reject `NULL` workspace, then call upstream static context/stream initializers. The streaming initializer ignores `max_window_size` at initialization time but workspace sizing still queries `ZSTD_estimateDStreamSize(max_window_size)`. Reset calls use `ZSTD_reset_session_only`.

## Dependencies

The file includes kernel module/string/kernel headers, `<linux/zstd.h>` public wrapper types, and `common/zstd_deps.h`. It relies on linked upstream decompression, dictionary, frame parsing, and common error code implementations.

## Integration Points

Kernel users of compressed data call these exported `zstd_*` symbols. The file also carries common error helpers with a note that `zstd_compress` depends on `zstd_decompress`, making this module part of the compression module's dependency chain.

## Risks

By-reference dictionaries require the referenced dictionary bytes to outlive the dictionary object. Static contexts require callers to use a workspace at least as large as the estimator reports. Return values follow Zstd's `size_t` error convention and must be checked. Ignoring `max_window_size` in `zstd_init_dstream()` is an API compatibility detail that depends on workspace sizing and upstream stream behavior.

## Test and Build Signals

Build signals include exported decompression symbols and successful linkage with common/decompression objects. Runtime signals include one-shot and streaming decompression round trips, dictionary decompression, frame compressed-size discovery, frame header parsing for partial and full headers, and correct error-code/name reporting.
