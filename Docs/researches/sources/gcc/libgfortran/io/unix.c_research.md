# Research: sources/gcc/libgfortran/io/unix.c

## Purpose
`unix.c` implements the concrete stream backends used by libgfortran I/O on Unix-like and MinGW targets. It provides raw file-descriptor I/O, buffered file I/O, memory-backed internal-file streams, file opening and scratch-file creation, file identity checks, unit-wide flushing, and INQUIRE-style filesystem predicates.

## Important APIs/data structures
- Central private data structure: `unix_stream`, which embeds `stream st` plus offsets, buffer metadata, file length, file descriptor, cached `stat` identity, and an `unbuffered` flag.
- Stream backend vtables:
  - `raw_vtable` for direct syscall-backed I/O.
  - `buf_vtable` for buffered external-file I/O.
  - `mem_vtable` and `mem4_vtable` for internal character and character(kind=4) files.
- Public constructors and queries: `open_external`, `open_internal`, `open_internal4`, `input_stream`, `output_stream`, `error_stream`, `mem_alloc_w`, `mem_alloc_r`, `mem_alloc_w4`, `mem_alloc_r4`, `find_file`, `compare_file_filename`, `close_share`, `file_exists`, `file_size`, `inquire_*`, `flush_if_preconnected`, `stream_isatty`, `stream_ttyname`.
- Important helpers:
  - raw backend: `raw_read`, `raw_write`, `raw_seek`, `raw_tell`, `raw_size`, `raw_truncate`, `raw_close`.
  - buffered backend: `buf_flush`, `buf_read`, `buf_write`, `buf_seek`, `buf_truncate`, `buf_close`, `buf_markeor`.
  - internal-file backend: `mem_read`, `mem_write`, `mem_seek`, and their kind=4 variants.

## Control flow
- External file creation starts in `open_external`:
  - scratch files go through `tempfile`,
  - regular files go through `regular_file`,
  - descriptors are normalized with `fix_fd`,
  - optional share locks are applied by `open_share`,
  - the fd is wrapped by `fd_to_stream`.
- `fd_to_stream` examines `fstat` results and chooses either a buffered or raw backend:
  - regular files generally use `buf_vtable`,
  - terminals/pipes/non-regular files usually use `raw_vtable`,
  - unformatted units may still use buffered I/O but flush at statement boundaries.
- Raw backend operations are thin syscall wrappers with EINTR retry behavior and chunking for reads/writes larger than roughly 2 GB.
- Buffered backend operations maintain distinct logical, physical, and buffer offsets:
  - reads try to satisfy requests from cached data,
  - writes stage into the buffer unless the request is large enough to bypass it,
  - `buf_markeor` conditionally flushes at end-of-record/end-of-statement.
- Internal-file streams are created by `open_internal` and `open_internal4` using caller-provided memory. Their backend never allocates storage for contents; it only tracks offsets and copies to/from the existing Fortran character buffer.
- `find_file` traverses the global unit tree under `unit_rwlock`, compares file identity using `stat` or MinGW-specific file IDs, then acquires the matching unit’s private lock using the same waiting/closed protocol as `unit.c`.
- `flush_all_units` performs a lock-aware tree traversal that avoids deadlock by trylocking unit mutexes under the global lock, then retrying specific units outside the tree lock.
- INQUIRE helpers such as `inquire_sequential`, `inquire_direct`, and `inquire_readwrite` convert filesystem metadata and access checks into Fortran `YES`/`NO`/`UNKNOWN` strings.

## Dependencies
- `io.h` provides runtime types, allocation helpers, options, and error machinery.
- `unix.h` defines the abstract `stream`/`stream_vtable` interface that this file implements.
- `async.h` is included because stream shutdown and flush behavior can interact with units managed by async-aware callers.
- POSIX or platform APIs used here include `read`, `write`, `lseek`, `fstat`, `stat`, `open`, `close`, `fcntl`, `isatty`, `ttyname_r`, and temporary-file helpers; MinGW paths also use Win32 file-identity and temp-path APIs.
- The file relies on the unit registry globals from `unit.c`, especially `unit_root`, `unit_rwlock`, and `unlock_unit`-compatible locking conventions.

## Integration points
- `transfer.c` and the formatted-buffer layer use the `stream` vtable through `sread`, `swrite`, `sseek`, `stell`, `ssize`, `struncate`, `sflush`, `sclose`, and `smarkeor`.
- `unit.c` calls `input_stream`, `output_stream`, `error_stream`, `open_internal`, and `open_internal4` when building unit objects.
- OPEN/INQUIRE/CLOSE flows elsewhere in libgfortran depend on `open_external`, file identity helpers, share locking, and existence/size predicates from this file.
- Preconnected Fortran units map directly to process stdio descriptors here, with `flush_if_preconnected` bridging libc buffering to the runtime’s descriptor model.

## Risks
- Buffered I/O correctness depends on careful management of `logical_offset`, `physical_offset`, `buffer_offset`, `active`, and `ndirty`. Bugs here can silently corrupt reads/writes or break mixed seek/read/write sequences.
- Raw close semantics intentionally special-case `EINTR`; altering that logic can lead to double-closing reused file descriptors.
- External file identity differs across POSIX and MinGW. The fallback filename-comparison path on some Windows filesystems is weaker than inode/device matching.
- Temporary-file and share-locking behavior is highly platform-dependent. Regressions are likely to be target-specific and may not appear on a single developer machine.
- Internal-file kind=4 handling uses byte/element conversions that are easy to misread; changes there can break wide-character internal I/O without affecting ordinary file tests.

## Test/build signals
- The source is dense with `#ifdef` branches for MinGW, Cygwin, `HAVE_MKSTEMP`, `HAVE_FTRUNCATE`, `HAVE_TTYNAME_R`, and buffering options, so cross-platform build coverage is essential.
- Comments explicitly call out large-I/O chunking and preconnected-stream flushing, indicating regression tests should include huge transfers, pipes/ttys, and mixed libc/runtime stdio usage.
- Because `find_file` and `flush_all_units` share the registry locking protocol with `unit.c`, concurrency tests that open, flush, and close files from multiple threads are valuable.
