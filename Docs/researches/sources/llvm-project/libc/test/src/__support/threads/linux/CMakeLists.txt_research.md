# Research: sources/llvm-project/libc/test/src/__support/threads/linux/CMakeLists.txt

## Purpose
Registers Linux-specific raw mutex and raw read/write lock tests under the common support-thread suite.

## Important APIs/Data Structures
Uses `add_libc_test` for `raw_mutex_test` and `raw_rwlock_test`.

## Control Flow
When the Linux subdirectory is selected, both tests are declared. `raw_mutex_test` includes extra runtime dependencies for mmap, munmap, exit, and signal/mman macros; `raw_rwlock_test` depends on raw rwlock support.

## Dependencies
Raw mutex test depends on `libc.src.__support.threads.raw_mutex`, `mmap`, `munmap`, `exit`, and relevant header macros. Raw rwlock test depends on `libc.src.__support.threads.raw_rwlock`.

## Integration Points
Hooks Linux synchronization primitive tests into the shared `libc-support-threads-tests` target.

## Risks
The raw mutex test uses process-shared state and fork/clone in source, so missing syscall or mmap dependencies would break configuration or runtime.

## Test/Build Signals
CMake should emit both Linux test binaries with complete dependency closure.
