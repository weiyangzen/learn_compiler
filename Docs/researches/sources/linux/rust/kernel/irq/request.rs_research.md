# Research: sources/linux/rust/kernel/irq/request.rs

## Purpose
This file provides Rust ownership wrappers for Linux IRQ registration. It exposes `IrqRequest`, `Registration<T>`, and `ThreadedRegistration<T>` so drivers can register hard IRQ handlers or paired hard/threaded handlers while tying callback lifetime to Rust pinning and device-managed cleanup.

## Important APIs/data structures
`IrqReturn` and `ThreadedIrqReturn` mirror kernel `irqreturn_t` values. `Handler` models a hard IRQ callback, while `ThreadedHandler` models a hard callback plus process-context threaded callback. `IrqRequest<'a>` carries a bound device and IRQ number, with unsafe construction because validity is supplied by the device-specific caller. `RegistrationInner` stores the IRQ number and callback cookie and frees the IRQ in its pinned drop. `Registration<T>` and `ThreadedRegistration<T>` store a pinned `Devres<RegistrationInner>` plus the handler.

## Control flow
`Registration::new` initializes the handler first, then initializes `RegistrationInner` through `Devres::new`, calling `request_irq` with `this` as the cookie. The C callback casts the cookie back to the Rust registration, obtains a bound device from the `Devres`, and dispatches to `T::handle`. `ThreadedRegistration::new` follows the same pattern with `request_threaded_irq`, using separate callbacks for the hard IRQ and thread function. Dropping `RegistrationInner` calls `free_irq`, which blocks until active handlers finish.

## Dependencies
The implementation depends on `bindings::{request_irq, request_threaded_irq, free_irq, synchronize_irq}`, `devres::Devres`, `device::{Device, Bound}`, `irq::flags::Flags`, `sync::Arc`, allocator-backed `Box`, pin-init macros, and `error::to_result`.

## Integration points
Device drivers should acquire an `IrqRequest` from a validated device path, then pin-initialize a registration, often inside `Arc`. The `synchronize` methods integrate with device lifetime by either using `try_access` or requiring the caller to pass the bound `Device`.

## Risks
The safety boundary is the cookie and address stability: callbacks assume the cookie points to the pinned registration until `free_irq`. Handler code runs in interrupt context unless it is the threaded callback, so sleeping or taking invalid locks in `Handler::handle` is a driver bug. `IrqRequest::new` is unsafe because an invalid IRQ/device association can register the wrong interrupt source.

## Test/build signals
The file contains doctest-style examples for regular and threaded registration. Build coverage depends on Rust-for-Linux pin-init expansion, IRQ bindings, `Devres`, and the generated kernel bindings exposing the relevant IRQ functions and constants.
