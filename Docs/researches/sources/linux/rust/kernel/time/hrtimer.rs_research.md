# Research: sources/linux/rust/kernel/time/hrtimer.rs

## Purpose
This file implements intrusive high-resolution timers for Rust kernel types. It wraps `struct hrtimer`, defines the traits that connect an embedded timer field to its containing object, and models absolute/relative, pinned/unpinned, soft/hard timer modes.

## Important APIs/data structures
`HrTimer<T>` owns an opaque C `hrtimer`. `HasHrTimer<T>` identifies the timer field and container relation, normally via `impl_has_hr_timer!`. `HrTimerPointer`, `UnsafeHrTimerPointer`, and `ScopedHrTimerPointer` model how different pointer owners keep the timer target alive. `RawHrTimerCallback` is the C callback bridge, `HrTimerCallback` is the Rust user callback, and `HrTimerHandle` cancels potentially running timers. `HrTimerCallbackContext` allows forwarding from inside callbacks. Mode types implement sealed `HrTimerMode` with clock source and expiration type.

## Control flow
`HrTimer::new` calls `hrtimer_setup` with the callback function from `T::Pointer::run`, the selected clock ID, and the selected C mode. Starting a timer through `HasHrTimer::start` calls `hrtimer_start_range_ns`. Handles cancel through `HrTimer::raw_cancel`, which calls `hrtimer_cancel` and waits for running handlers. Timer expiry enters the pointer-specific `RawHrTimerCallback::run`, recovers the container from the embedded timer, builds a callback context, calls `T::run`, and converts the restart decision to C.

## Dependencies
The file depends on `time::{ClockSource, Delta, Instant}`, `Opaque`, pin-init, container-of support, generated hrtimer mode constants, and the submodules for `Arc`, pinned reference, pinned mutable reference, and boxed pointer ownership.

## Integration points
The submodules implement pointer-specific ownership and callback recovery. Client types embed `HrTimer<Self>`, implement `HrTimerCallback`, and use `impl_has_hr_timer!` to connect field layout to the generic timer API. `HrTimerInstant<T>` aliases the correct clock-specific `Instant` for forwarding and expiry snapshots.

## Risks
All safety rests on stable intrusive field layout, pinning, and lifetime of the containing object until the timer is canceled or callback completes. Leaking handles is acceptable only for safe owning pointer types, not for stack-allocated pinned references. Callback context APIs must only be constructed by the C callback bridge. Hard/soft IRQ mode selection affects what the callback may do.

## Test/build signals
The module contains examples for boxed, `Arc`, immutable pinned stack, and mutable pinned stack timers. Build requires hrtimer bindings, timer mode constants, pin-init, and generated container macros. Runtime tests should cover start, cancel, restart, forward, scoped cancellation, and handle drop while a callback is running.
