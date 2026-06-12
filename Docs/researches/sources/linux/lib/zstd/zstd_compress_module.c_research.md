# Research: sources/linux/lib/zstd/zstd_compress_module.c

## Purpose

`zstd_compress_module.c` provides the Linux kernel wrapper API for Zstd compression. It adapts the upstream `ZSTD_*` compression API to exported `zstd_*` functions, including static workspace initialization, streaming compression, dictionary compression, compression-parameter queries, and external sequence producer support.

## Important APIs and Data Structures

- Compression-level helpers: `zstd_min_clevel()`, `zstd_max_clevel()`, `zstd_default_clevel()`, `zstd_compress_bound()`, `zstd_get_params()`, and `zstd_get_cparams()`.
- Context/workspace helpers: `zstd_cctx_workspace_bound()`, `zstd_cctx_workspace_bound_with_ext_seq_prod()`, `zstd_cstream_workspace_bound()`, `zstd_cstream_workspace_bound_with_ext_seq_prod()`, `zstd_init_cctx()`, `zstd_create_cctx_advanced()`, and `zstd_free_cctx()`.
- Dictionary helpers: `zstd_create_cdict_byreference()` and `zstd_free_cdict()`.
- Compression operations: `zstd_compress_cctx()`, `zstd_compress_using_cdict()`, `zstd_init_cstream()`, `zstd_reset_cstream()`, `zstd_compress_stream()`, `zstd_flush_stream()`, `zstd_end_stream()`, `zstd_register_sequence_producer()`, and `zstd_compress_sequences_and_literals()`.
- `zstd_cctx_init()` maps `zstd_parameters` onto individual `ZSTD_cParameter` values and handles pledged source size.
- `ZSTD_FORWARD_IF_ERR` propagates upstream size_t error codes unchanged.

## Control Flow

One-shot compression initializes or resets a `ZSTD_CCtx`, sets pledged input size and all compression/frame parameters, and then calls `ZSTD_compress2()` or dictionary compression. Streaming initialization creates a static stream from caller-provided workspace, translates Linux API pledged size `0` to `ZSTD_CONTENTSIZE_UNKNOWN`, initializes parameters, and then uses upstream stream/flush/end calls. Workspace-bound helpers synthesize `ZSTD_CCtx_params`, optionally register a dummy external sequence producer, and query upstream size estimators.

## Dependencies

The file depends on kernel module/string/kernel headers, `<linux/zstd.h>` public wrapper types, `common/zstd_deps.h`, `common/zstd_internal.h`, and `compress/zstd_compress_internal.h`. It relies on upstream Zstd context, dictionary, stream, parameter, and sequence APIs being linked into the compressor module.

## Integration Points

Kernel users call these exported `zstd_*` symbols instead of upstream names. The module bridges Linux-specific workspace allocation conventions with upstream static and dynamic Zstd contexts. External sequence producer support connects specialized kernel callers to Zstd's sequence/literal compression path.

## Risks

Parameter translation must preserve Linux API semantics, especially `pledged_src_size == 0` meaning unknown for streams. Workspace-bound helpers must include any extra state required by external sequence producers, or static initialization can fail later. By-reference dictionaries require the caller to keep dictionary memory alive. Returned `size_t` values may be either byte counts or Zstd error codes, so callers must use `zstd_is_error()`/`ZSTD_isError()`.

## Test and Build Signals

Build signals include exported symbol availability and successful module linkage with common Zstd symbols. Runtime signals include successful static context initialization with estimated workspace sizes, one-shot and streaming compression round trips, dictionary compression, error propagation for bad parameters, and external sequence producer paths reserving enough workspace.
