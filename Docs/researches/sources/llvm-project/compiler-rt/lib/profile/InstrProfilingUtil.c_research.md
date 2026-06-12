# Research: sources/llvm-project/compiler-rt/lib/profile/InstrProfilingUtil.c

## Purpose
This file implements shared utility functions for profile file paths, directory creation, locks, memory mapping/fallback reads, host names, signal handling, page release, and atexit handling.

## Important APIs/Data Structures
Important APIs include `__llvm_profile_recursive_mkdir`, dir-mode setters/getters, atomic fallbacks, `lprofGetHostName`, `lprofLockFd`, `lprofUnlockFd`, `lprofLockFileHandle`, `lprofOpenFileEx`, `lprofGetFileContentBuffer`, `lprofReleaseBuffer`, `lprofGetPathPrefix`, `lprofApplyPathPrefix`, path separator finders, `lprofSuspendSigKill`, `lprofRestoreSigKill`, `lprofReleaseMemoryPagesToOS`, and `lprofAtExit`.

## Control Flow
Utilities create parent directories incrementally, select lock mechanisms from compile-time features, open merge files with locks, prefer mmap for reading profile files unless disabled/unsafe, apply `GCOV_PREFIX` stripping, temporarily disable parent-death SIGKILL during writes, release pages with `madvise`/Fuchsia decommit, and wrap AIX atexit behavior with a destructor-managed stack.

## Dependencies
The file depends on POSIX or Windows filesystem APIs, optional AIX mount APIs, uname, Linux/FreeBSD signal APIs, Fuchsia VMAR APIs, `InstrProfiling.h`, and `InstrProfilingUtil.h`.

## Integration Points
`GCDAProfiling.c` and `InstrProfilingFile.c` rely on these helpers for path handling, locks, directory creation, mmap reads, and atexit registration. `InstrProfilingPort.h` uses fallback atomic functions from this file when compiler atomics are unavailable.

## Risks
Lock fallbacks can allow concurrent corruption on unsupported filesystems. Mmap safety is platform-specific, especially on AIX remote filesystems. Environment-variable behavior affects testability and runtime output paths.

## Test/Build Signals
Build signals come from platform feature macros such as `COMPILER_RT_HAS_FCNTL_LCK`, `COMPILER_RT_HAS_FLOCK`, and `COMPILER_RT_HAS_UNAME`. Runtime signals include successful directory creation, profile merging without corruption, and fallback diagnostics when mmap or locks are unavailable.
