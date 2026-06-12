# Research: sources/linux/tools/perf/util/header.c

## Purpose

`header.c` implements perf.data and perf pipe header handling for the perf tool. It serializes capture metadata into named header feature sections, reads those sections back into `struct perf_env` and session state, handles legacy/new magic and endian detection, and processes synthetic header records in pipe mode.

## Important APIs/Data Structures

The exported surface includes feature bit helpers `perf_header__set_feat()`, `perf_header__clear_feat()`, and `perf_header__has_feat()`, header writers `perf_session__write_header()`, `perf_session__inject_header()`, `perf_header__write_pipe()`, and readers/processors `perf_file_header__read()`, `perf_session__read_header()`, `perf_header__process_sections()`, `perf_event__process_feature()`, `perf_event__process_attr()`, `perf_event__process_event_update()`, `perf_event__process_tracing_data()`, and `perf_event__process_build_id()`. `header_feat__name()` exposes feature names from the `feat_ops` dispatch table.

Central local structures are `struct perf_file_attr`, `struct feat_fd`, `struct perf_file_section`, and the `feat_ops[HEADER_LAST_FEATURE]` table. `feat_fd` abstracts either an fd-backed feature section or an in-memory pipe-mode feature payload, and each feature op provides optional `write`, `print`, and `process` callbacks.

## Control Flow

Write paths collect session metadata from the evlist, host system, perf PMUs, topology helpers, BPF state, AUX trace state, and `perf_env`. `perf_session__do_write_header()` writes event ids and attrs, computes data and feature offsets, delegates feature emission to `perf_header__adds_write()`, then rewrites the fixed `struct perf_file_header` at file offset zero.

Read paths first try pipe format through `perf_header__read_pipe()`. For regular files, `perf_file_header__read()` validates magic, ABI size, endianness, section overlap, feature bitmap layout, and data offsets. `perf_session__read_header()` rebuilds an evlist from file attrs and ids, then calls `perf_header__process_sections()` to walk enabled feature sections and dispatch to `feat_ops`.

Pipe-mode records are processed one record at a time by `perf_event__process_feature()` and related `perf_event__process_*()` functions. Feature records can update `header->last_feat`, fill `perf_env`, rebuild groups, import AUX trace indexes, process trace-event metadata, or apply event update records to existing evsels.

## Dependencies

This file depends on perf core types from `evlist`, `evsel`, `session`, `data`, `pmu`, `pmus`, `symbol`, `dso`, `build-id`, `cputopo`, `cacheline`, `bpf-event`, `clockid`, and `time-utils`. It uses Linux bitmap/rbtree/string helpers, endian swap helpers from `memswap.h`, sysfs/procfs readers, optional libtraceevent and libbpf support, and low-level `readn()`/`writen()` helpers from internal perf libraries.

## Integration Points

The file is the metadata boundary between `perf record`, `perf report`, `perf inject`, pipe input, and tooling that repipes synthetic events. It fills `session->machines.host.env`, reconstructs event ids so samples map back to evsels, supplies CPU/NUMA/cache/memory topology to reporting code, feeds build ids into machine/DSO state, and exposes `feat_ops` to synthetic-event generation.

## Risks

Header parsing is security-sensitive because it consumes perf.data files. The code has many upper bounds (`MAX_*`) and section-size checks, but feature-specific readers must maintain those guards when formats grow. Endian handling is complex for legacy feature bitmaps because on-disk unsigned-long size is ambiguous. Pipe mode and regular-file mode share feature callbacks but differ in `feat_fd` backing, so callbacks that assume seekable fds or direct buffers can regress one mode. Some optional BPF/tracing paths compile differently depending on build configuration.

## Test/Build Signals

Build signals include successful compilation with and without `HAVE_LIBTRACEEVENT` and `HAVE_LIBBPF_SUPPORT`. Runtime checks should cover `perf record`/`perf report`, `perf report --header` and `--header-only` style output, pipe-mode `perf record | perf report`, `perf inject`, cross-endian or legacy perf.data fixtures, malformed section sizes, missing data size warnings, build-id import, group reconstruction, and AUX trace index processing.
