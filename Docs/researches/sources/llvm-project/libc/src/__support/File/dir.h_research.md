# Research: sources/llvm-project/libc/src/__support/File/dir.h

## Purpose
Declares a platform-independent `Dir` class for implementing POSIX directory APIs through OS-specific helper functions.

## Important APIs/Data Structures
The header declares `platform_opendir`, `platform_closedir`, `platform_fetch_dirents`, and class `Dir` with `open`, `read`, `close`, and `getfd`. `Dir` owns a file descriptor, read cursor, fill size, 1024-byte dirent buffer, and mutex.

## Control Flow
Construction is private and only `Dir::open` can create instances. Consumers call `read` repeatedly and then `close`, which is documented to clean up only on success.

## Dependencies
It depends on `cpp::span`, `ErrorOr`, config macros, libc `Mutex`, and `<dirent.h>`.

## Integration Points
Platform directories implement the declared hooks; generic dirent functions use `Dir` as their state object.

## Risks
The buffer stores variable-length `struct dirent` records as raw bytes, so platform fetchers must return correctly packed entries. `BUFSIZE` is fixed and may require OS behavior compatible with partial getdents reads. The class is non-copyable and self-deleting on close.

## Test/Build Signals
Builds require a platform implementation of the three hooks. Tests should validate descriptor exposure, record alignment, mutex-protected reads, and resource cleanup.
