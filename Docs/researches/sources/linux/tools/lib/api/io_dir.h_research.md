# Research: sources/linux/tools/lib/api/io_dir.h

## Purpose
This header implements lightweight directory iteration directly on `getdents64`, avoiding stdio `DIR *` overhead for tools that scan directories with minimal allocation.

## Important APIs/Data Structures
- `perf_getdents64()` wraps the `getdents64` syscall, with architecture-specific syscall number fallback definitions.
- `struct io_dirent64` mirrors the Linux dirent64 record layout used by the syscall.
- `struct io_dir` stores a directory fd, available bytes, next record pointer, and a small fixed buffer of four entries.
- Inline helpers: `io_dir__init`, `io_dir__rewinddir`, `io_dir__readdir`, and `io_dir__is_dir`.

## Control Flow
1. Initialize with an already-open directory fd.
2. `io_dir__readdir()` calls `getdents64` when buffered bytes are exhausted, then returns the current entry and advances by `d_reclen`.
3. `io_dir__rewinddir()` seeks fd offset to zero and clears buffered bytes.
4. `io_dir__is_dir()` trusts `d_type` when known, otherwise falls back to `fstatat()` relative to the directory fd.

## Dependencies
- Linux syscall ABI and `SYS_getdents64` numbers.
- `<dirent.h>`, `<fcntl.h>`, `<sys/stat.h>`, `<sys/syscall.h>`, `<linux/limits.h>`, and unistd APIs.
- Optional `MEMORY_SANITIZER` path zeroes syscall output buffers before use.

## Integration Points
- Useful in performance-sensitive Linux tools scanning sysfs/procfs/debugfs directories.
- Avoids heap allocation and exposes raw record names/types.

## Risks
- Hard-coded syscall numbers can become a portability issue on unsupported architectures.
- The fixed buffer of four `io_dirent64` records may be small for long names or many entries, causing frequent syscalls.
- Direct `getdents64` record layout assumptions are Linux-specific.
- `io_dir__is_dir()` mutates `dent->d_type`, which callers should expect.

## Test/Build Signals
- Compile tests should cover target architectures where `SYS_getdents64` is not predefined.
- Runtime tests should scan directories with known entries, unknown `d_type` behavior, rewind, and long filenames.
