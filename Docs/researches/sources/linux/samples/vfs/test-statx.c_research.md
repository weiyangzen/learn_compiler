# Research: sources/linux/samples/vfs/test-statx.c

## Purpose
`test-statx.c` exercises the `statx()` syscall and prints file metadata in a format similar to `/bin/stat`, with optional raw structure dumping.

## Important APIs/data structures
It defines a local `statx()` syscall wrapper, uses `struct statx` and `struct statx_timestamp` from Linux headers, and supports flags for sync behavior, symlink following, automount suppression, basic-stat omission, and raw output.

## Control flow
`main()` parses options interleaved with paths, sets `atflag`, `mask`, and `raw`, calls `statx()` for each path, optionally dumps the raw structure as hex, and formats fields through `dump_statx()`. `print_time()` converts timestamps with local timezone data; `dump_statx()` interprets type, device IDs, permissions, ownership, timestamps, and attribute bits.

## Dependencies
It depends on Linux stat/fcntl UAPI headers, syscall availability, libc time formatting, and host headers that may require the local workaround around glibc `statx` names.

## Integration points
It is a simple userspace probe for kernel `statx` behavior and a regression aid for metadata masks and attribute reporting.

## Risks
Unsupported syscall numbers fall back to `-1` and fail at runtime. Output depends on filesystem support for each `STATX_*` field and on local timezone conversion.

## Test/build signals
Build via `samples/vfs/Makefile`. Runtime success prints `statx(path) = 0`, a result mask, formatted metadata, and optional hex bytes for `-R`.
