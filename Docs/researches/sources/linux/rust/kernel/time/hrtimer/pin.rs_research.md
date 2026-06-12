# Research: sources/linux/rust/kernel/time/hrtimer/pin.rs

## Purpose
This file implements hrtimer support for stack or externally owned timer targets addressed as `Pin<&T>`. It is for pinned shared references where the timer handle must not outlive the borrowed object.

## Important APIs/data structures
`PinHrTimerHandle<'a, T>` stores `Pin<&'a T>` and cancels on drop. `UnsafeHrTimerPointer for Pin<&T>` starts the timer under an unsafe lifetime contract. `RawHrTimerCallback for Pin<&T>` reconstructs a pinned shared reference for `HrTimerCallback::run`.

## Control flow
`start` derives a raw `*const T` from the pinned reference, calls `T::start`, and returns a handle that stores the reference. `cancel` finds the timer field and calls `HrTimer::raw_cancel`. The callback casts the C hrtimer, finds the containing `T`, forms `&T`, pins it, constructs `HrTimerCallbackContext`, and invokes the Rust callback.

## Dependencies
The file depends on parent hrtimer traits, `HrTimer`, `HrTimerCallbackContext`, and `core::pin::Pin`.

## Integration points
Through the blanket `ScopedHrTimerPointer` implementation in `hrtimer.rs`, callers can safely use `Pin<&T>` via `start_scoped`, ensuring the handle is dropped before the borrowed object can go away.

## Risks
`UnsafeHrTimerPointer::start` is unsafe because leaking the returned handle could let a timer outlive the borrowed target. The callback constructs a pinned reference from a raw pointer, so the original pinning and `HasHrTimer` container relation must be correct.

## Test/build signals
The parent module's stack-based immutable timer example exercises this implementation. Tests should prefer `start_scoped` and verify cancellation before scope exit.
