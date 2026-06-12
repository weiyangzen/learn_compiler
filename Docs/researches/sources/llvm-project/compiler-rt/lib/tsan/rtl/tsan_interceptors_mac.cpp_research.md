# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_interceptors_mac.cpp

## Purpose
This Darwin-only file supplies ThreadSanitizer interceptors for synchronization and runtime APIs that are specific to Apple platforms and not covered by the generic POSIX interceptor set. It makes OSAtomic, OSSpinLock, os_lock, os_unfair_lock, XPC callbacks, Objective-C `@synchronized`, `swapcontext`, and selected libc++ internals visible to TSan's happens-before model.

## Important APIs/Data Structures
Key exported interceptors are generated with `TSAN_INTERCEPTOR` and include `OSAtomicAdd*`, `OSAtomicCompareAndSwap*`, `OSSpinLock*`, `os_unfair_lock*`, `objc_sync_enter`, `objc_sync_exit`, and mangled libc++ shared pointer and `call_once` functions. The file defines `kMacOrderBarrier`, `kMacOrderNonBarrier`, and `kMacFailureOrder` to map Apple atomic APIs onto TSan atomic memory orders. `fake_shared_weak_count` mirrors the relevant libc++ reference-count control block fields. Tagged Objective-C pointers use an `AddrHashMap` to synthesize stable synchronization addresses.

## Control Flow
Most interceptors enter through `SCOPED_TSAN_INTERCEPTOR`, call the real runtime function, and surround it with TSan synchronization operations. Lock acquisition paths call `Acquire` or `MutexPostLock` after successful real locking; unlock paths call `Release` or `MutexUnlock` before delegating. XPC interceptors wrap user blocks so handler execution acquires a release made when the handler or message was installed. The libc++ shared pointer interceptors reimplement decrement-and-destroy paths with visible TSan atomic operations.

## Dependencies
The file depends on Darwin headers (`libkern/OSAtomic.h`, `objc/objc-sync.h`, `os/lock.h`, optional `xpc/xpc.h`), the interception layer, `tsan_interceptors.h`, `tsan_interface.h`, and `tsan_interface_ann.h`.

## Integration Points
It integrates with generic TSan atomics from `tsan_interface_atomic.cpp`, mutex modeling from the RTL, dynamic allocation through `user_alloc` for tagged Objective-C synchronization addresses, and Apple interposition initialization from the broader interceptor startup path.

## Risks
The file reimplements ABI-sensitive libc++ internals by symbol name and layout; libc++ ABI changes could break modeling. Tagged pointer synchronization leaks small allocations by design. New Apple APIs gated by SDK macros can be compile-time fragile. Conservative OSAtomic ordering avoids false negatives but can hide ordering bugs.

## Test/Build Signals
Build coverage requires `SANITIZER_APPLE`. Useful test signals include Darwin TSan tests for OSAtomic, os_unfair_lock, Objective-C `@synchronized`, XPC callback synchronization, `swapcontext`, shared pointer destruction races, and SDK-version builds that include or omit newer lock APIs.
