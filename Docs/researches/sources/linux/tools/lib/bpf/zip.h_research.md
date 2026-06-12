# Research: sources/linux/tools/lib/bpf/zip.h

## Purpose
Declares libbpf's lightweight ZIP archive reader interface and documents the subset of ZIP features it supports.

## Important APIs/Data Structures
Declares opaque `struct zip_archive` and visible `struct zip_entry`. `zip_entry` exposes compression method, non-NUL-terminated name pointer and length, data pointer and length, and file data offset. APIs are `zip_archive_open`, `zip_archive_close`, and `zip_archive_find_entry`.

## Control Flow
The intended lifecycle is open archive, find one or more entries by name, consume the returned mapped bytes, and close archive. Entry pointers remain tied to the archive mapping lifetime.

## Dependencies
Includes `linux/types.h` for fixed-width kernel-style types. Implementation relies on POSIX file and mmap APIs.

## Integration Points
Used by libbpf components that need direct access to files inside archives while keeping dependency and feature surface small.

## Risks
The comment says `zip_archive_open` returns NULL on error, while implementation returns `ERR_PTR`; callers must follow implementation conventions. Names are not NUL-terminated, and data may be compressed.

## Test/Build Signals
Header compile tests should validate type visibility. Behavioral tests in `zip.c` should verify open/find/close lifecycle and caller handling of compression and non-terminated names.
