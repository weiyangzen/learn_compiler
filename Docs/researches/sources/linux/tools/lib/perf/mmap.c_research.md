# Research: sources/linux/tools/lib/perf/mmap.c

## Purpose

`mmap.c` implements libperf's perf-event ring-buffer management and user-space counter read path. It handles mapping, unmapping, reference counts, head/tail synchronization, event iteration, wraparound copying, overwrite-mode ranges, and direct counter reads from the perf metadata page.

## Important APIs and Data Structures

Public-facing functions include `perf_mmap__init()`, `perf_mmap__mmap_len()`, `perf_mmap__mmap()`, `perf_mmap__munmap()`, `perf_mmap__get()`, `perf_mmap__put()`, `perf_mmap__read_head()`, `perf_mmap__consume()`, `perf_mmap__read_init()`, `perf_mmap__read_done()`, `perf_mmap__read_event()`, and `perf_mmap__read_self()`. Internals include `overwrite_rb_find_range()`, `__perf_mmap__read_init()`, and `perf_mmap__read()`.

## Control Flow

Initialization sets fd, overwrite mode, callbacks, and refcount. Mapping stores mask/base/fd/cpu. A read pass checks the refcount, snapshots head/tail into `start` and `end`, validates available data, reads one record at a time by `header.size`, copies records that straddle the ring boundary, and updates `prev` or the kernel tail through `consume()`. `read_done()` refreshes `prev` for overwrite mode. `read_self()` loops on the metadata-page seqlock, reads timing and PMU index data, then combines the kernel offset with an architecture-specific direct counter read.

## Dependencies

The file depends on `sys/mman.h`, Linux ring-buffer and perf-event metadata helpers, `perf/event.h`, `perf/evsel.h`, internal mmap/lib headers, refcounts, barriers, `READ_ONCE`, math helpers, and architecture inline assembly for x86, arm64, and riscv counter reads.

## Integration Points

`mmap.h` exposes the read API. `test-evlist.c` drains events through `perf_mmap__read_event()`, while `test-evsel.c` validates user-space reads through `perf_evsel__mmap_base()` and `perf_evsel__read()`.

## Risks

Ring-buffer correctness depends on head/tail ordering, mask arithmetic, valid `header.size`, and preserving wrapped records through `event_copy`. Overwrite-mode buffers read backward and need special range detection. `perf_mmap__read_self()` is architecture- and kernel-capability-sensitive and returns failure when user PMU access is unavailable.

## Test and Build Signals

Tracepoint mmap tests should count generated events correctly, and user-read tests should observe increasing hardware counts when `cap_user_rdpmc` or equivalent support is present. Build signals include successful compilation across supported architectures and correct fallback stubs elsewhere.
