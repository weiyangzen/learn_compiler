# Research: sources/linux/rust/kernel/time/hrtimer/tbox.rs

## Purpose
This file implements hrtimer support for timer targets owned by `Pin<Box<T, A>>`. It transfers the boxed allocation into a timer handle so the target stays alive until the timer is canceled and the handle is dropped.

## Important APIs/data structures
`BoxHrTimerHandle<T, A>` stores a `NonNull<T>` that came from `Box::into_raw`, plus allocator marker state. It implements `HrTimerHandle`, drops by canceling and reconstructing the box, and is returned by `HrTimerPointer for Pin<Box<T, A>>`.

## Control flow
`start` removes the `Pin` wrapper without moving the allocation, converts the box into a raw pointer, starts the embedded timer, and returns a handle owning that pointer. `cancel` finds the timer field and calls `HrTimer::raw_cancel`. The callback recovers the containing `T`, constructs `Pin<&mut T>`, creates a callback context, and invokes `T::run`.

## Dependencies
The file depends on parent hrtimer traits, `HrTimer`, `HrTimerCallbackContext`, `Box`, allocator traits, `Pin`, and `NonNull`.

## Integration points
This implementation is used when `HrTimerCallback::Pointer<'a> = Pin<Box<Self, A>>`. It supports allocated intrusive timers that need mutable pinned callback access and automatic deallocation after handle drop.

## Risks
The handle invariant that `inner` came from `Box::into_raw` is essential; reconstructing the wrong pointer would double-free or corrupt memory. Callback code receives mutable pinned access, so the boxed object must not be otherwise mutably accessed while queued or running.

## Test/build signals
The parent module's boxed intrusive timer example covers this implementation. Runtime coverage should verify callback restart, handle cancellation, and deallocation on handle drop.
