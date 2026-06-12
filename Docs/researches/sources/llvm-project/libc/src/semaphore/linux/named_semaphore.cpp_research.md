# Research: sources/llvm-project/libc/src/semaphore/linux/named_semaphore.cpp

## Purpose
This source implements Linux named semaphore backing operations using `/dev/shm`, temporary files, atomic `link`, mmap, and the internal `Semaphore` object.

## Important APIs/Data Structures
- Primary symbols: no exported function in this file; it provides helpers or build metadata.
- Key data structures are `Semaphore`, `ErrorOr<T>`, translated `/dev/shm/sem.*` paths, randomized temporary paths, and mmap-backed shared storage.
- Direct includes: `src/semaphore/linux/semaphore.h`, `hdr/errno_macros.h`, `hdr/fcntl_macros.h`, `src/__support/CPP/array.h`, `src/__support/CPP/limits.h`, `src/__support/CPP/new.h`, `src/__support/CPP/string_view.h`, `src/__support/OSUtil/linux/syscall_wrappers/close.h`, `src/__support/OSUtil/linux/syscall_wrappers/ftruncate.h`, `src/__support/OSUtil/linux/syscall_wrappers/getrandom.h`, `src/__support/OSUtil/linux/syscall_wrappers/link.h`, `src/__support/OSUtil/linux/syscall_wrappers/mmap.h`, ... .

## Control Flow
- `Semaphore::open` translates the name, opens or creates backing storage, initializes a temporary mmaped semaphore for new objects, publishes it atomically with `link`, and cleans up mappings/files on errors; close unmaps and unlink removes the name.

## Dependencies
- Semaphore files depend on Linux `/dev/shm` naming, `open`/`link`/`unlink`/`mmap`/`munmap`/`ftruncate`/`getrandom` wrappers, and shared `Semaphore` layout.
- Direct include surface: `src/semaphore/linux/semaphore.h`, `hdr/errno_macros.h`, `hdr/fcntl_macros.h`, `src/__support/CPP/array.h`, `src/__support/CPP/limits.h`, `src/__support/CPP/new.h`, `src/__support/CPP/string_view.h`, `src/__support/OSUtil/linux/syscall_wrappers/close.h`, `src/__support/OSUtil/linux/syscall_wrappers/ftruncate.h`, `src/__support/OSUtil/linux/syscall_wrappers/getrandom.h`, ... .

## Integration Points
- Integrated as part of the LLVM libc semaphore subsystem; public callers reach `named_semaphore` through libc ABI headers while this source connects to internal support code.

## Risks
- Named semaphore behavior has filesystem race, permission, cleanup, shared-memory lifetime, and cross-process visibility risks.
- Negative syscall returns must be converted consistently to `libc_errno` or API-specific return values.
- Manual allocation or mapping requires precise cleanup on every success and failure path.

## Test/Build Signals
- Build should compile and link the matching LLVM libc entrypoint/header target for named_semaphore.
- Tests should cover create/open with and without `O_EXCL`, invalid names/values, cross-process visibility where available, close/unlink, and cleanup after failed creation.
