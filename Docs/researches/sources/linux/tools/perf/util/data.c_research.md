# Research: sources/linux/tools/perf/util/data.c

## Purpose
`data.c` implements perf.data file and directory handling. It opens, creates, closes, reads, writes, seeks, rotates, sizes, and recognizes perf data files, including pipe mode, multi-file directory mode, kcore side directories, and backup handling.

## Important APIs/Data Structures
- `perf_data__open()` and `perf_data__close()` are the main lifecycle functions for `struct perf_data`.
- `perf_data__create_dir()`, `perf_data__open_dir()`, and `perf_data__close_dir()` manage directory-mode data files.
- `perf_data__read()`, `perf_data__write()`, and `perf_data__seek()` abstract fd versus stdio-backed access.
- `perf_data__switch()` rotates an output file to a postfix path and optionally reopens the original path.
- Kcore helpers provide `perf_data__make_kcore_dir()`, `has_kcore_dir()`, `perf_data__kallsyms_name()`, and guest kallsyms lookup.
- `is_perf_data()` checks the perf magic in a file.

## Control Flow
Opening starts with `check_pipe()`, which maps path `"-"` or FIFO stdin/stdout to pipe mode and optionally stdio. Non-pipe opens default a null path to `perf.data`, back up existing write targets to `.old`, detect directory mode for reads, then open either the header file in a directory or a single file.

Directory creation allocates `data.N` files and retries fd exhaustion after raising `RLIMIT_NOFILE`. Directory reads scan regular files named `data.*` after the header has provided the directory version. Close paths walk all per-file entries and free owned paths.

I/O helpers route through `readn`/`writen`, `fread`/`fwrite`, `lseek`, or `fseeko` depending on `use_stdio`. Size calculation adds the header file and directory data files unless the directory format says it is a single-file directory.

## Dependencies
- Uses `data.h` structures and inline helpers.
- Depends on perf utility helpers including `rm_rf_perf_data()`, perf magic checking in `header.h`, debug printing, nofile rlimit raising, and internal `readn`/`writen`.
- Uses POSIX file, directory, stat, rename, mkdir, and stdio APIs.

## Integration Points
- Core file abstraction for perf record/report/inject/data-convert sessions.
- Directory format integrates with header `DIR_FORMAT` feature through `data->dir.version`.
- AUX trace, symbol, kcore, and conversion code obtain fds and paths through this layer.

## Risks
- Directory scanning accepts any regular `data.*` file and does not sort entries here; consumers must not assume ordering beyond later handling.
- Backup removal uses `rm_rf_perf_data()` and can fail on unknown files, preventing overwrite.
- Pipe mode cannot seek and can use stdio only in limited cases.
- `has_kcore_dir()` uses prefix matching for `kcore_dir`, so similarly prefixed entries count as present.
- Error returns mix negative errno and `-1` in older perf style; callers need to preserve context.

## Test/Build Signals
- Tests should cover reading missing, empty, foreign-owned, pipe, single-file, and directory perf.data inputs.
- Write tests should verify `.old` backup rotation, directory creation, fd limit retry behavior, and `perf_data__switch()`.
- `is_perf_data()` should accept files with valid perf magic and reject short or unrelated files.
