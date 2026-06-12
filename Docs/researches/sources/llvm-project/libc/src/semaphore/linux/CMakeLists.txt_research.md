# Research: sources/llvm-project/libc/src/semaphore/linux/CMakeLists.txt

## Purpose
This CMake file defines build targets and dependency edges for the semaphore subset so LLVM libc can compile the listed entrypoints and helper libraries in the right platform configuration.

## Important APIs/Data Structures
- Primary symbols: `named_semaphore`, `semaphore`.
- Key data structures are `Semaphore`, `ErrorOr<T>`, translated `/dev/shm/sem.*` paths, randomized temporary paths, and mmap-backed shared storage.

## Control Flow
- CMake reads the target declarations, associates sources and headers with entrypoint/helper libraries, and exposes dependencies to parent libc build files.

## Dependencies
- Semaphore files depend on Linux `/dev/shm` naming, `open`/`link`/`unlink`/`mmap`/`munmap`/`ftruncate`/`getrandom` wrappers, and shared `Semaphore` layout.

## Integration Points
- Integrated by parent LLVM libc CMake files, which consume these targets when assembling libc entrypoint object libraries and platform-specific builds.

## Risks
- Named semaphore behavior has filesystem race, permission, cleanup, shared-memory lifetime, and cross-process visibility risks.
- Negative syscall returns must be converted consistently to `libc_errno` or API-specific return values.
- Manual allocation or mapping requires precise cleanup on every success and failure path.

## Test/Build Signals
- Build should compile the CMake targets declared here and resolve all listed dependencies.
- Tests should cover create/open with and without `O_EXCL`, invalid names/values, cross-process visibility where available, close/unlink, and cleanup after failed creation.
