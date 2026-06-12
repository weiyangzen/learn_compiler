# Research: sources/linux/tools/perf/util/header.h

## Purpose

`header.h` declares the perf.data header format, feature identifiers, in-memory header state, and public APIs for reading, writing, printing, injecting, and processing perf header metadata.

## Important APIs/Data Structures

The header feature enum assigns stable ids from `HEADER_TRACING_DATA` through `HEADER_CLN_SIZE`, reserves `HEADER_FEAT_BITS` bits for the feature bitmap, and distinguishes full-only feature display from compact output through `struct perf_header_feature_ops`.

Important data structures are `struct perf_file_section`, the on-disk `struct perf_file_header`, the pipe-only `struct perf_pipe_file_header`, the in-memory `struct perf_header`, and `struct feat_fd`. `struct perf_file_header` stores magic, header size, attr section, data section, ignored event-type section, and feature bitmap. `struct perf_header` stores the parsed version, byte-swap requirement, data/feature offsets, active feature bitmap, last known feature id, and `struct perf_env`.

Public APIs include `perf_file_header__read()`, `perf_session__read_header()`, `perf_session__write_header()`, `perf_session__inject_header()`, `perf_session__data_offset()`, `perf_header__write_pipe()`, feature bit helpers, `perf_header__set_cmdline()`, `perf_header__process_sections()`, `perf_header__fprintf_info()`, and synthetic event processors.

## Control Flow

Writers set feature bits in `struct perf_header`, then `header.c` uses this declaration layer to lay out attrs, data, feature sections, and pipe headers. Readers populate `struct perf_header`, then iterate feature sections via `perf_header__process_sections()` and callback into feature processors.

`struct feat_writer` and `struct feat_copier` define the injection hook: an injector can copy selected feature sections from an input file into an output writer before falling back to normal feature generation.

## Dependencies

The declarations depend on Linux perf event ABI types, Linux bitmaps and integer types, `struct perf_env`, libperf CPU maps, and forward declarations for perf sessions, evlists, tools, and events. Consumers need the concrete definitions from the corresponding perf util modules.

## Integration Points

This header is included by perf session, synthetic event, data conversion, reporting, and architecture-specific CPUID helpers. The feature enum is an on-disk contract, so changes must stay synchronized with the `feat_ops` table and feature record processing.

## Risks

Feature ids are persistent file-format values; reordering or reusing ids would break old perf.data files. `DECLARE_BITMAP(adds_features, HEADER_FEAT_BITS)` is convenient in memory but historically tricky on disk because unsigned-long size and endianness vary. Empty or missing feature callbacks are meaningful, so callers must tolerate feature bits that have no print or process action.

## Test/Build Signals

Compilation validates the public declarations against users in `header.c` and synthetic-event code. Behavioral signals include successful read/write round trips for all enabled header features, compatible parsing of old header versions, correct feature-name reporting, and successful injection when a `feat_copier` is provided.
