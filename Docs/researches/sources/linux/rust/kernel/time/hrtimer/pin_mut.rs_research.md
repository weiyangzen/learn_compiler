# Research: sources/linux/rust/kernel/time/hrtimer/pin_mut.rs

## Purpose
This file implements hrtimer support for timer targets addressed as `Pin<&mut T>`. It allows callbacks to receive pinned mutable access while the handle encodes the borrowed lifetime.

## Important APIs/data structures
`PinMutHrTimerHandle<'a, T>` stores a non-null raw pointer plus `PhantomData<&'a mut T>`. It implements `HrTimerHandle` by canceling on demand and on drop. `UnsafeHrTimerPointer for Pin<&mut T>` starts the timer, and `RawHrTimerCallback for Pin<&mut T>` reconstructs `Pin<&mut T>` for the callback.

## Control flow
`start` temporarily gets the pinned mutable target without moving it, converts it to `NonNull<T>`, starts the embedded timer, and returns a lifetime-bearing handle. `cancel` finds and cancels the timer field. The C callback recovers the containing `T`, creates `&mut T`, pins it, builds context, and calls `T::run`.

## Dependencies
The file depends on hrtimer traits, `HrTimer`, `HrTimerCallbackContext`, `NonNull`, `PhantomData`, and `Pin`.

## Integration points
The implementation is intended for scoped mutable stack timers through `ScopedHrTimerPointer::start_scoped`, and for callbacks whose `Pointer<'a>` is `Pin<&'a mut Self>`.

## Risks
The raw `NonNull<T>` in the handle is only valid while the original mutable borrow lives; leaking the handle is unsound. The callback creates mutable access from a raw pointer, so concurrent access must be excluded by the timer handle and API contract.

## Test/build signals
The parent module's mutable stack-timer example exercises this path. Tests should verify restart and cancellation behavior where callbacks mutate shared state through the pinned mutable target.
