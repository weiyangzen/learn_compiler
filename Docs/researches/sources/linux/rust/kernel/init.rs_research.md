# Research: sources/linux/rust/kernel/init.rs

## Purpose
This file extends the `pin-init` crate for kernel use. It defines a smart-pointer initialization trait and convenience macros that default fallible initializer errors to `kernel::error::Error`.

## Important APIs and Data Structures
- `pub trait InPlaceInit<T>` abstracts smart pointers that can allocate and initialize `T` in place.
- Associated type `PinnedSelf` represents either `Self` or `Pin<Self>` depending on pointer semantics.
- `try_pin_init` and `pin_init` initialize pinned values.
- `try_init` and `init` initialize movable values.
- `try_init!` wraps `pin_init::init!` with default error `Error`.
- `try_pin_init!` wraps `pin_init::pin_init!` with default error `Error`.

## Control Flow
Trait default methods adapt arbitrary initializer error types into `kernel::Error` by wrapping the underlying initializer in `pin_init_from_closure` or `init_from_closure`. Implementors provide the allocation-specific `try_*` methods. The macros simply forward tokens to `pin_init` macros while injecting the kernel default error.

## Dependencies
The file depends on `pin_init::{Init, PinInit, init_from_closure, pin_init_from_closure}`, kernel allocation flags/errors, and kernel error conversion. Documentation examples depend on `Opaque` and pinned drop patterns but do not add runtime dependencies.

## Integration Points
Kernel smart pointers such as `KBox`, `Arc`, and device-resource wrappers use `InPlaceInit` so callers can write `KBox::pin_init(...)` or similar. Many C-backed Rust abstractions in this subset use `try_pin_init!` for safe initialization of `Opaque` fields.

## Risks
The safety model remains the `pin-init` safety model: unsafe initializer closures must either fully initialize or return an error leaving memory safely deallocatable. Default error conversion can obscure custom error types if authors use the convenience methods where exact errors matter.

## Test/Build Signals
The file is primarily exercised by compile-time macro expansion and trait implementations elsewhere. Documentation examples illustrate intended patterns. Build failures in pin-init-heavy modules are the main signal if this layer changes.
