# Research: sources/linux/fs/ext2/trace.h

## Purpose
This header declares ext2 trace events for direct-I/O read/write entry, exit, buffered fallback, and write end I/O completion.

## Important APIs and Data Structures
`DECLARE_EVENT_CLASS(ext2_dio_class)` captures common fields from `struct kiocb`, `struct iov_iter`, and return values. `DEFINE_DIO_RW_EVENT()` creates `ext2_dio_write_begin`, `ext2_dio_write_end`, `ext2_dio_write_buff_end`, `ext2_dio_read_begin`, and `ext2_dio_read_end`. `TRACE_EVENT(ext2_dio_write_endio)` records completion size and status.

## Control Flow
At compile time, trace macros generate declarations or definitions depending on whether `CREATE_TRACE_POINTS` is set. At runtime, instrumented ext2 code passes I/O context into the generated tracepoint calls, which snapshot device, inode, size, offset, length, flags, sync/async state, and result.

## Dependencies
The header depends on `<linux/tracepoint.h>`, `TRACE_IOCB_STRINGS`, `file_inode()`, `iov_iter_count()`, and `is_sync_kiocb()`. It must be included through the kernel trace-event pattern ending with `<trace/define_trace.h>`.

## Integration Points
`trace.c` instantiates the events, while ext2 I/O implementation files can include this header and call the generated trace functions. The `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` definitions tell the trace generator how to find this local header.

## Risks
Tracepoint ABI field changes affect diagnostic scripts and perf/ftrace consumers. Using live inode and iterator state means callers should trace at points where those structures are valid and stable enough to inspect. Incorrect `TRACE_INCLUDE_*` settings can break generated trace headers.

## Test and Build Signals
Build should generate trace headers cleanly and link ext2 without trace symbol errors. Runtime smoke tests can enable the `ext2` trace system and confirm direct I/O read/write activity emits the declared fields.
