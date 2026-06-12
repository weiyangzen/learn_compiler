# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/linux.cpp

## Purpose
`linux.cpp` implements Scudo’s legacy Linux platform layer: page size, process abort, memory mapping, memory protection, page release, environment access, mutexes, time, CPU/thread IDs, randomness, raw logging, and abort-message support.

## Important APIs/data structures
It defines `getPageSize`, `die`, `map`, `unmap`, `setMemoryPermission`, `releasePagesToOS`, `getEnv`, `HybridMutex::{tryLock,lockSlow,unlock,assertHeldImpl}`, `getMonotonicTime`, `getMonotonicTimeFast`, `getNumberOfCPUs`, `getThreadID`, `getRandom`, `outputRaw`, and `setAbortMessage`. The mutex state enum uses `Unlocked`, `Locked`, and `Sleeping`.

## Control flow
`map` builds `mmap` protection/flags from Scudo flags, adds MTE protection on AArch64 when requested, and optionally names Android VMAs. `HybridMutex` spins in the header then uses futex wait/wake on the slow path. `getRandom` tries `getrandom` first, then `/dev/urandom` only when the syscall is unavailable.

## Dependencies
It is gated by `SCUDO_LINUX` and uses Linux syscalls, libc, `common.h`, `linux.h`, `mutex.h`, `report_linux.h`, and `string_utils.h`.

## Integration points
The file backs platform APIs declared in `common.h` and `HybridMutex` declared in `mutex.h`. Newer code may prefer `MemMapLinux`, but legacy users still call these functions.

## Risks
The legacy mapping functions are marked for deprecation. Futex state transitions must remain exact to avoid deadlocks. `MAP_FIXED` remaps can overwrite existing mappings if callers pass bad addresses.

## Test/build signals
Linux allocator tests, mapping/protection tests, randomness tests, and mutex contention tests exercise this file. Android builds additionally validate VMA naming and abort-message hooks.
