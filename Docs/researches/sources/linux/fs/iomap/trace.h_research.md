# Research: sources/linux/fs/iomap/trace.h

## Purpose
This header defines iomap trace events for readpage/readahead, folio ranges, iterator mappings, ioend construction, and direct I/O lifecycle. The comments explicitly state these tracepoints are not a stable kernel ABI.

## Important APIs and Data Structures
Trace classes include `iomap_readpage_class`, `iomap_range_class`, and `iomap_class`. Events include `iomap_readpage`, `iomap_readahead`, `iomap_writeback_folio`, `iomap_release_folio`, `iomap_invalidate_folio`, `iomap_dio_invalidate_fail`, `iomap_dio_rw_queued`, `iomap_zero_iter`, `iomap_iter_dstmap`, `iomap_iter_srcmap`, `iomap_add_to_ioend`, `iomap_iter`, `iomap_dio_rw_begin`, and `iomap_dio_complete`. String tables map iomap types, operation flags, iomap flags, and direct-I/O flags to readable output.

## Control Flow
The header uses standard tracepoint macro flow: declare event classes, instantiate events with `DEFINE_EVENT`, define standalone `TRACE_EVENT`s, then set `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` before including `trace/define_trace.h`. When included normally, it provides declarations; when included from `trace.c` with `CREATE_TRACE_POINTS`, it emits definitions.

## Dependencies
It depends on `linux/tracepoint.h`, inode/iomap structures, `TRACE_IOCB_STRINGS`, and block device major/minor helpers. Event fields read inode device, inode number, file size, iomap address/offset/length/type/flags, and I/O request state.

## Integration Points
`direct-io.c`, `ioend.c`, and `iter.c` emit these tracepoints. Kernel tracing tools consume the generated `iomap` trace system for diagnostics.

## Risks
Trace format changes can break external tooling despite the non-ABI warning. Event fast-assign blocks read live inode and iomap state, so callers must pass initialized objects.

## Test and Build Signals
Compilation validates macro consistency. Runtime signals include enabling `iomap:*` events while running sparse-file seeks, FIEMAP, buffered writeback, and direct I/O to confirm expected event emission and readable symbolic flags.
