# Research: sources/linux/tools/perf/util/data.h

## Purpose
`data.h` defines perf's data-file abstraction. It models a perf.data input/output as a single file, pipe, stdio stream, or directory of data files and declares the operations implemented in `data.c`.

## Important APIs/Data Structures
- `enum perf_data_mode` distinguishes read and write opens.
- `enum perf_dir_version` distinguishes single-file directory compatibility from current directory layout.
- `struct perf_data_file` wraps a path, fd or `FILE *`, size, and `use_stdio` flag.
- `struct perf_data` owns the main file, path, mode flags, force/in-place flags, and directory metadata.
- Inline helpers expose fd, read/write mode, pipe, directory, and single-file directory state.
- Function declarations cover open/close, I/O, seek, switch, directory creation/open/close, size, kcore/kallsyms helpers, and perf magic detection.

## Control Flow
The header supplies predicates and fd extraction used throughout perf. Runtime flow is in `data.c`: callers initialize `struct perf_data`, set mode/path/options, call `perf_data__open()`, perform reads/writes/seeks, then close.

## Dependencies
- Includes stdio, bool, unistd, and Linux integer types.
- The directory version constants must stay in sync with perf.data header feature interpretation.

## Integration Points
- Used by `perf_session__new()`, data conversion, auxtrace buffer loading, record output, and symbol/kcore helpers.
- `perf_data_file__fd()` is used by code needing a raw descriptor even when the wrapper is stdio-backed.

## Risks
- The union requires `use_stdio` to be correct before accessing `fd` or `fptr`.
- Callers must initialize enough fields before open; uninitialized `mode`, `path`, or `file.fd` values can produce wrong pipe/file behavior.
- Directory metadata is meaningful only after the header has been parsed or directory creation completed.

## Test/Build Signals
- Compile-time users should exercise inline helpers across fd and stdio modes.
- Runtime tests should combine session creation with file, pipe, and directory data objects.
