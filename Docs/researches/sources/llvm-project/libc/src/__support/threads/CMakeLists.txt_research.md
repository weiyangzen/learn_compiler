# Research: sources/llvm-project/libc/src/__support/threads/CMakeLists.txt

## Purpose
Defines the build graph for libc threading support, selecting platform-specific futex, mutex, condition variable, thread, call-once, fork callback, and identifier targets.

## Important APIs/Data Structures
Targets include `mutex_common`, `sleep`, `spin_lock`, `futex_utils`, `raw_mutex`, `raw_rwlock`, `unix_mutex`, `unix_rwlock`, `mutex`, `fork_callbacks`, `thread_common`, `thread`, `callonce`, `CndVar`, and `identifier`.

## Control Flow
The file first registers generic headers, then adds `${LIBC_TARGET_OS}` if present. If platform futex support exists, it builds futex-backed raw locks and Unix wrappers; otherwise, non-platform thread modes may fall back to a simpler mutex target. Thread, callonce, and condition-variable targets are only created when their platform prerequisites exist.

## Dependencies
Depends on CMake target availability, `LIBC_TARGET_OS`, `LIBC_CONF_THREAD_MODE`, `LLVM_LIBC_FULL_BUILD`, and configuration-defined spin counts.

## Integration Points
This is the central build switchboard for pthread, C11 thread, fork, and synchronization code in libc.

## Risks
Target-gating mistakes can silently omit synchronization features on a platform. The dependency on full-build mode for `identifier` affects whether thread IDs are cached through libc's own `Thread` state.

## Test/Build Signals
Build matrices should cover Linux, Darwin, single-thread, and full-build modes. Missing target errors or skipped `CndVar`/`thread` targets indicate integration breakage.
