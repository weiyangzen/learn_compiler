# Research: sources/linux/tools/lib/perf/lib.c

## Purpose

`lib.c` provides small low-level I/O helpers for libperf and defines the global `page_size` used by mmap sizing code. The helpers guarantee exact byte counts unless an error or EOF occurs.

## Important APIs and Data Structures

The exported helpers are `readn()`, `preadn()`, and `writen()`. Internal `ion()` implements retrying read/write loops for contiguous buffers. `unsigned int page_size` is a global shared with mmap code.

## Control Flow

`ion()` loops until all requested bytes are transferred, retries on `EINTR`, returns immediately on other errors or zero-length transfer, and asserts that the final pointer advance equals the requested size. `readn()` and `writen()` choose read or write mode through `ion()`. `preadn()` repeats `pread()` while advancing both buffer pointer and file offset.

## Dependencies

The file depends on POSIX `read`, `write`, `pread`, `errno`, Linux `BUG_ON`, and internal lib declarations. It uses pointer arithmetic on the buffer as it advances through partial transfers.

## Integration Points

These helpers support libperf code that needs complete record or metadata I/O rather than short POSIX transfers. `page_size` is consumed by `mmap.c` to locate ring-buffer data after the metadata page and to compute mapping lengths.

## Risks

Callers must handle short return or zero return as failure to complete the requested size. `ion()` casts away const for write buffers but does not modify them. `page_size` must be initialized before mmap length calculations are trusted.

## Test and Build Signals

Build success validates prototypes from internal headers. Runtime signals include successful full-size reads/writes despite `EINTR` and mmap tests operating with correct page-size offsets.
