# Research: sources/gcc/libstdc++-v3/src/c++11/futex.cc

## Purpose
This file implements the Linux futex-backed wait paths used by libstdc++ atomic synchronization primitives. It provides blocking support with realtime and monotonic timeout handling, plus fallbacks for older kernels.

## Important APIs/Data Structures
The main methods are `__atomic_futex_unsigned_base::_M_futex_wait_until`, `_M_futex_wait_until_steady`, and `_M_futex_notify_all`. Important state includes the `futex_clock_realtime_unavailable` and `futex_clock_monotonic_unavailable` atomics, syscall operation constants, and the `relative_timespec` helper.

## Control Flow
For untimed waits, the code issues a plain `SYS_futex` wait and tolerates `EINTR`/`EAGAIN`. For timed waits it first tries absolute-time futex bitset operations; if the kernel reports `ENOSYS`, it records that fact and falls back to computing a relative timeout from `gettimeofday` or `clock_gettime` before retrying with the legacy wait syscall.

## Dependencies
This file is compiled only with `_GLIBCXX_HAS_GTHREADS`, Linux futex support, and lock-free atomics. It includes chrono, syscall and time headers, `ext/numeric_traits.h`, and debug assertions from `<debug/debug.h>`.

## Integration Points
The implementation backs higher-level wait/notify behavior in libstdc++ concurrency facilities that use `bits/atomic_futex.h`. It is a foundational blocking primitive for futures, atomic waits, and other synchronization code.

## Risks
Kernel-version differences and time representation differences are explicit risk areas, which is why the file tracks unsupported absolute-time syscalls and handles time64 layouts carefully. Timeout correctness is also delicate because negative absolute times and overflow must not silently block forever.

## Test/Build Signals
Meaningful validation needs multithreaded runtime tests for timed and untimed waits, interruption, timeout expiration, and fallback behavior on kernels lacking newer futex operations. Build guards themselves are a strong signal about supported target environments.
