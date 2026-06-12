# Research: sources/linux/tools/lib/api/fs/fs.c

## Purpose
This file implements generic filesystem mountpoint discovery, optional mounting, and simple sysfs/procfs/filename read/write helpers for libapi. It abstracts common Linux pseudo-filesystems used by tools: sysfs, procfs, debugfs, tracefs, hugetlbfs, and bpffs.

## Important APIs/Data Structures
- `struct fs`: filesystem name, known mountpoint list, cached path, mount mutex, and magic number.
- `FS()` macro generates `<fs>__mountpoint()`, `<fs>__mount()`, and `<fs>__configured()` for each supported filesystem.
- Known mount lists include `/sys`, `/proc`, `/sys/kernel/debug`, `/sys/kernel/tracing`, `/sys/kernel/debug/tracing`, and `/sys/fs/bpf`.
- Read/write helpers: `filename__read_int`, `filename__read_ull`, `filename__read_xll`, `filename__read_str`, `filename__write_int`, `procfs__read_str`, `sysctl__read_int`, and multiple `sysfs__read_*` functions.

## Control Flow
1. Filesystem mountpoint functions run one-time initialization with `pthread_once()`.
2. Initialization first checks an uppercase `<FS>_PATH` environment override, then known mountpoints via `statfs()` magic, then scans `/proc/mounts`.
3. `<fs>__mount()` returns a cached mountpoint or tries to mount the filesystem at an overload/default path under a mutex.
4. File helpers open a concrete path, read into small buffers or through `struct io`, parse values, close, and return `0` or negative/error status.
5. Sysfs/procfs wrappers construct a path under the discovered mountpoint before delegating to filename helpers.

## Dependencies
- Linux pseudo-filesystems and magic constants, with local fallbacks for missing definitions.
- `pthread_once` and `pthread_mutex_t` for initialization/mount synchronization.
- `statfs(2)`, `mount(2)`, `/proc/mounts`, file I/O, and libc parsing.
- `../io.h` for buffered string and bool reads.
- `debug-internal.h` is included but this file does not emit diagnostics in the shown code.

## Integration Points
- Used by `cpu.c`, `tracing_path.c`, and other tools needing stable pseudo-filesystem paths.
- Environment overrides such as `SYSFS_PATH` support testing and nonstandard roots.
- Installed `fs.h` exposes the public API to external tools linking libapi.

## Risks
- `mount_overload()` uses `snprintf(upper_name, name_len, ...)` and then uppercases only `name_len` bytes, which appears too small for the intended `PERF_<name>_ENVIRONMENT` variable and can prevent overrides from working as intended.
- `filename__write_int()` writes the full 64-byte buffer, not the formatted string length, which can write trailing garbage/NUL bytes to sysfs-style files.
- `filename__read_ull_base()` treats `ULLONG_MAX` as failure even if it is a legitimate parsed value and does not check `errno` or end pointer.
- `fs__read_mounts()` caches the first matching filesystem type without validating magic at that path.
- Cached paths are never refreshed, so mount changes after first call are invisible.

## Test/Build Signals
- Build requires pthread and Linux filesystem headers.
- Unit tests should cover environment overrides, known mountpoint validation, `/proc/mounts` fallback, absent filesystem behavior, and read/write helpers.
- Runtime success is visible through non-NULL `<fs>__mountpoint()`/`<fs>__mount()` and `0` returns from read helpers.
