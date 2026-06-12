# Research: sources/gcc/libsanitizer/tsan/tsan_interceptors_mac.cpp

## Purpose
Implements Apple-specific interceptors outside libdispatch, covering deprecated OSAtomic APIs, spin/unfair locks, XPC callbacks, Objective-C synchronization, `swapcontext`, and selected libc++ synchronization primitives.

## Important APIs/Data Structures
- Macro families for OSAtomic wrappers: arithmetic, bitwise, CAS, and bit-test interceptors.
- Lock interceptors: `OSSpinLock*`, `os_lock_*`, `os_unfair_lock_*`.
- XPC interceptors: `xpc_connection_set_event_handler`, `xpc_connection_send_barrier`, `xpc_connection_send_message_with_reply`, `xpc_connection_cancel`.
- Objective-C helpers: `IsTaggedObjCPointer`, `GetOrCreateSyncAddress`, `SyncAddressForObjCObject`, plus `objc_sync_enter/exit`.
- Context-switch and C++ runtime helpers: `swapcontext`, fake libc++ shared-count vtable shape, `call_once_callback_args`, and interceptors for shared_ptr refcount release and `__call_once`.

## Control Flow
Atomic wrappers redirect operations into TSan-visible atomic intrinsics with conservative memory orders because Apple aliases barrier and non-barrier symbols. Lock wrappers call the real API and then emit `Acquire`/`Release` or mutex bookkeeping around the lock address. XPC wrappers release on submission and acquire in asynchronous callbacks. `objc_sync_*` maps tagged pointers to synthesized stable addresses and uses mutex tracking APIs. `swapcontext` inlines special handling to avoid recursive interception issues. libc++ interceptors reimplement or wrap internal shared-count and `call_once` functions so synchronization embedded inside system libraries becomes visible to TSan.

## Dependencies
Depends on Apple-only system headers, the interception library, sanitizer hash maps, TSan runtime/interface helpers, Objective-C and XPC APIs, and blocks/language support.

## Integration Points
Complements generic interceptors by covering Apple runtime facilities that would otherwise execute synchronization invisibly inside system libraries or language runtimes.

## Risks
Much of this file relies on private or unstable implementation details: deprecated OSAtomic semantics, mangled libc++ internal names, fake vtable layouts, and XPC/ObjC behaviors. These hooks are powerful but fragile across SDK, deployment target, and libc++ version changes.

## Test/Build Signals
Built only under `SANITIZER_APPLE`. Signals include Apple-specific TSan tests for Objective-C `@synchronized`, unfair locks, OSAtomic compatibility, XPC callback ordering, and false-positive reduction for `shared_ptr` destruction and `call_once`.
