# Research: sources/linux/tools/perf/util/compress.h

## Purpose
Declares optional compression/decompression helpers for gzip, lzma, and zstd support in perf.

## Important APIs/data structures
Declares gzip and lzma file decompression probes under feature macros. Defines `struct zstd_data`, holding zstd stream objects and compression level when `HAVE_ZSTD_SUPPORT` is enabled. Declares zstd init/fini, streaming compression to records, and streaming decompression.

## Control flow
When lzma or zstd support is not built in, inline stubs return failure/false for lzma and success/no-op/zero for zstd helpers, allowing callers to compile without optional libraries.

## Dependencies
Depends on stdbool, stddef, stdio, sys/types, Linux compiler annotations, and optional zstd headers.

## Integration points
Used by perf data reading/writing paths that need to detect or transform compressed data.

## Risks
Stub semantics differ by backend: missing lzma reports unsupported, while missing zstd init/fini are no-ops and stream functions return zero. Callers must interpret backend-specific return values carefully.

## Test/build signals
Build matrix should include with and without zlib, lzma, and zstd. Runtime tests should cover compressed detection, decompression failures, streaming boundaries, and record header processing.
