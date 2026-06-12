# Research: sources/linux/rust/pin-init/examples/error.rs

## Purpose
This file defines a small common error type for pin-init examples that need a single error value compatible with infallible initialization and optional allocation errors.

## Important APIs/Data Structures
`Error` is an empty debug-printable struct. It implements `From<Infallible>` unconditionally and `From<std::alloc::AllocError>` when the `alloc` feature is enabled.

## Control Flow
The `From<Infallible>` implementation matches on the uninhabited value, so it can never execute. The allocation conversion discards details and returns `Error`. `main` only constructs the value to keep the example standalone.

## Dependencies
The file depends on `core::convert::Infallible` and conditionally on `std::alloc::AllocError` with the `allocator_api` feature.

## Integration Points
Other examples import this module when they need `? Error` in `pin_init!` or conversions from `Box`/`Arc` allocation failures into a local error type.

## Risks
The type carries no diagnostic information. In examples this is fine, but production code should retain errno or allocation context. The `AllocError` conversion is gated on `feature = "alloc"`, so examples relying on it must use matching features.

## Test/Build Signals
Build signal is successful use of `?` across infallible and allocation-producing initializers in neighboring examples. There is no meaningful runtime behavior beyond constructing `Error`.
