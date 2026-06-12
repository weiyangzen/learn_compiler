# Research: sources/gcc/libitm/config/linux/futex.cc

## Purpose
Provides the Linux futex wait/wake abstraction used by libitm’s blocking reader-writer lock implementation. It wraps raw futex syscalls and normalizes older-kernel behavior around `FUTEX_PRIVATE_FLAG`.

## Important APIs/Data Structures
Exports `futex_wait(std::atomic<int> *addr, int val)` and `futex_wake(std::atomic<int> *addr, int count)`. Internal state consists of the mutable operation codes `gtm_futex_wait` and `gtm_futex_wake`, which initially include `FUTEX_PRIVATE_FLAG` and are downgraded on `-ENOSYS`.

## Control Flow
Both wrappers call `sys_futex0`; if the kernel rejects private futexes with `-ENOSYS`, they switch permanently to plain `FUTEX_WAIT`/`FUTEX_WAKE` and retry. `futex_wait` treats `-EWOULDBLOCK` and `-ETIMEDOUT` as benign races, but raises `GTM_fatal` for faults and unexpected errors; `futex_wake` fatal-errors on any negative result.

## Dependencies
Includes `libitm_i.h`, `futex.h`, `<futex_bits.h>`, and `<errno.h>`. It depends on the target-specific or generic `sys_futex0` inline wrapper supplied by one of the `futex_bits.h` files.

## Integration Points
The Linux `gtm_rwlock` implementation is the direct consumer of these helpers. This file is therefore in the critical path for contended serial-mode locking and privatization-safety synchronization on Linux builds.

## Risks
Kernel feature fallback is mutable global state, so the first failure permanently changes later futex calls for the process. Fatal handling is intentionally strict, which is good for surfacing broken assumptions but can make rare kernel/API mismatches terminate the runtime immediately.

## Test/Build Signals
Contention tests that force both wait and wake paths are the meaningful runtime signal. On older kernels or special environments, observing the `-ENOSYS` fallback path is also a useful compatibility test.
