# Research: sources/linux/rust/pin-init/examples/mutex.rs

## Purpose
This example builds a user-space approximation of a kernel-style mutex using pin-init. It demonstrates a pinned wait list, a simple spinlock, guarded access to `UnsafeCell<T>`, and multi-threaded stress testing.

## Important APIs/Data Structures
`SpinLock` wraps an `AtomicBool` and returns `SpinLockGuard`. `CMutex<T>` has pinned `wait_list: ListHead`, `spin_lock`, `locked: Cell<bool>`, and pinned `data: UnsafeCell<T>`. `CMutexGuard` unlocks on drop and derefs to `T`. `WaitEntry` is a pinned stack node used while blocked.

## Control Flow
`CMutex::new` uses `pin_init!` to initialize the wait list and data in place. `lock` acquires the spinlock; if locked, it stack-pins a `WaitEntry` into the wait list, parks under `std`, and retries. Once available, it marks `locked` and returns a pinned guard. Dropping the guard clears `locked` and unparks the next waiter when available. The test `main` spawns workers that repeatedly increment shared state.

## Dependencies
It depends on the linked-list example, `pin_init::*`, atomics, `UnsafeCell`, `Cell`, `Pin`, and conditionally `std::sync::Arc`, threads, parking, and sleeping.

## Integration Points
This type is referenced by `pin-init` documentation and other examples such as `static_init.rs`. It models how pinned wait-list nodes can be embedded in synchronization primitives.

## Risks
The mutex is an example, not a production synchronization primitive. `Cell<bool>` and `UnsafeCell<T>` rely on the custom spinlock for synchronization. Parking has possible fairness and wakeup limitations. The unsafe cast used to initialize `UnsafeCell<T>` depends on layout compatibility.

## Test/Build Signals
`main` is test-enabled and, with `std`, verifies final count equals `workload * thread_count * 2`. Under Miri the workload is reduced.
