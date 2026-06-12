# Research: sources/linux/rust/kernel/time/hrtimer/arc.rs

## Purpose
This file implements high-resolution timer support for targets owned by `Arc<T>`. It lets an `Arc` keep the timer target alive while the timer may be queued or executing.

## Important APIs/data structures
`ArcHrTimerHandle<T>` stores the owning `Arc<T>`. It implements `HrTimerHandle` by canceling the embedded timer on demand and in `Drop`. `HrTimerPointer for Arc<T>` starts timers for `T: HasHrTimer<T> + HrTimerCallback`. `RawHrTimerCallback for Arc<T>` maps the C callback back to an `ArcBorrow<'_, T>`.

## Control flow
`start` takes ownership of an `Arc`, starts the embedded timer using `Arc::as_ptr`, and returns a handle that stores the `Arc`. `cancel` recovers the timer field from the `T` pointer and calls `HrTimer::raw_cancel`. When C invokes the callback, `run` casts the raw hrtimer to `HrTimer<T>`, recovers the containing `T`, creates an `ArcBorrow`, builds a callback context, and calls `T::run`.

## Dependencies
The file depends on the parent hrtimer traits and helpers plus `sync::Arc` and `ArcBorrow`.

## Integration points
This implementation is used when `HrTimerCallback::Pointer<'a> = Arc<Self>`. It is appropriate for shared timer objects that may be cloned and scheduled from multiple owners.

## Risks
The callback assumes the handle's stored `Arc` remains alive until callback return. Leaking the handle is safe for memory lifetime but may keep the object alive indefinitely and leave timer state active. Correctness also depends on the `HasHrTimer` field mapping being accurate.

## Test/build signals
The parent module's `ArcIntrusiveHrTimer` example covers this path. Runtime coverage should verify that dropping the handle cancels and that callback receives a valid borrowed target without taking a new reference count.
