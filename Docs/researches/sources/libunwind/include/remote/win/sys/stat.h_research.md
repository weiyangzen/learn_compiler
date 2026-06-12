# Research: sources/libunwind/include/remote/win/sys/stat.h

## Purpose
Introduces an approximate POSIX `sys/stat.h` replacement for MSVC builds so libunwind can compile file metadata access paths against familiar names.

## Important APIs/Data Structures
- Macros: `S_IFMT`, `S_IFDIR`, and predicate macro `S_ISDIR(m)`.
- `struct stat` contains device, inode, mode, link count, ownership, size, and timestamp fields.
- Function declarations: `stat(const char *path, struct stat *buf)` and `fstat(int fd, struct stat *buf)`.

## Control Flow
The header itself has no runtime behavior. It standardizes type and macro names expected by higher-level file-handling code.

## Dependencies
- Enabled only under `_MSC_VER`.
- Includes `<sys/types.h>` from the compatibility shim for `time_t` and related base types.

## Integration Points
- File discovery and ELF image loading code can inspect whether a path is a directory and fetch file metadata without source-level `#ifdef` churn.
- Link-time integration requires implementations of `stat` and `fstat`.

## Risks
- The struct layout is simplified and likely diverges from real POSIX and modern Windows CRT layouts.
- `st_size` is only `unsigned short`, which is not realistic for large files and can truncate metadata consumers if used directly.
- The header is explicitly incomplete and should not be treated as a general-purpose portability layer.

## Test/Build Signals
- Build signal: file metadata call sites compile under MSVC.
- Runtime signal: code that opens remote ELF images or checks directory paths works with the linked compatibility implementation and does not assume large-file-capable `st_size`.
