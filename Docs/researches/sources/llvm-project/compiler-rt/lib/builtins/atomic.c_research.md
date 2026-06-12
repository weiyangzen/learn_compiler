# Research: sources/llvm-project/compiler-rt/lib/builtins/atomic.c

## Purpose
Implements compiler support functions for arbitrary-sized C/C++ atomic operations using lock-free operations when possible and hashed locks otherwise.

## Important APIs/Data Structures
Exports/redefines `__atomic_compare_exchange_c`, `__atomic_exchange_c`, `__atomic_is_lock_free_c`, `__atomic_load_c`, `__atomic_store_c`. Important data structures are the platform-specific `Lock` type, the `locks` array sized by `SPINLOCK_COUNT`, and helper macros for lock-free case selection and optimized fixed-size variants.

## Control Flow
Each public operation first checks whether the size and alignment can use a lock-free C11 atomic builtin. If not, it hashes the target pointer to a shared lock, performs `memcpy`/`memcmp` or scalar updates while holding the lock, and releases it. Compare-exchange updates `expected` on failure; RMW macros generate fetch-add/sub/and/or/xor/nand variants.

## Dependencies
Includes `assembly.h`, `errno.h`, `libkern/OSAtomic.h`, `machine/atomic.h`, `pthread.h`, `stdbool.h`, `stddef.h`, `stdint.h`, `sys/types.h`, `sys/umtx.h`. Platform branches optionally use pthread mutexes, FreeBSD/DragonFly umtx semaphores, Apple OSSpinLock, or fallback C11 atomics for spinlocks.

## Integration Points
Compiler-generated calls to `__atomic_*` builtins use these routines when inline lock-free lowering is unavailable or when object size is not known at compile time.

## Risks
Risks include lock hash collisions reducing progress, deadlock if future two-location operations violate lock ordering, memory-order model mismatches, alignment checks for lock-free paths, and platform lock deprecation or availability.

## Test/Build Signals
Build signals are successful compilation on each platform branch and expected `__atomic_*` symbols. Runtime tests should cover sizes 1, 2, 4, 8, optional 16, unaligned pointers, compare-exchange success and failure, and contended multi-threaded RMW operations.

## Source Notes
This report is based on the listed file only. The file has 384 source lines. Exported or macro-level symbols detected here: `__atomic_compare_exchange_c`, `__atomic_exchange_c`, `__atomic_is_lock_free_c`, `__atomic_load_c`, `__atomic_store_c`. Includes detected here: `assembly.h`, `errno.h`, `libkern/OSAtomic.h`, `machine/atomic.h`, `pthread.h`, `stdbool.h`, `stddef.h`, `stdint.h`, `sys/types.h`, `sys/umtx.h`.
