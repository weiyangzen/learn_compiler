# Research: sources/linux/tools/testing/selftests/futex/functional/futex_wait.c

## Purpose
Tests futex wait/wake behavior for private futexes, SysV shared memory futexes, and file-backed shared mappings.

## Important APIs/Data Structures
Uses global `void *futex`, waiter thread function, `futex_wait`, `futex_wake`, SysV `shmget/shmat`, and file-backed `mmap`.

## Control Flow
Each test starts a waiter on a zero-valued futex, sleeps for readiness, wakes one waiter, checks the wake count, and cleans up mapping/file resources.

## Dependencies
Requires pthreads, futex syscall, SysV shared memory support, mmap, and kselftest harness.

## Integration Points
Core futex wait/wake coverage in the functional suite.

## Risks
Fixed sleeps can race on slow systems. The file-backed test creates `futex_shm_file` in the current directory.

## Test/Build Signals
Pass lines indicate private, anonymous shared, and file-backed wake success; skip occurs if `shmget` is unsupported.
