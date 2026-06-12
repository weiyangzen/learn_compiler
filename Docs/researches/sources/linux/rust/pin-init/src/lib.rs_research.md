# Research: sources/linux/rust/pin-init/src/lib.rs

## Purpose
This is the public `pin-init` runtime crate. It provides safe and fallible in-place initialization for pinned and movable values, plus macros and traits for structural pinning, stack initialization, zero initialization, and smart-pointer initialization.

## Important APIs/Data Structures
Public macros/re-exports include `pin_data`, `pinned_drop`, `Zeroable`, `MaybeZeroable`, `pin_init!`, `init!`, `stack_pin_init!`, `stack_try_pin_init!`, and `assert_pinned!`. Core traits are `PinInit<T, E>`, `Init<T, E>`, `InPlaceWrite<T>`, `PinnedDrop`, `Zeroable`, `ZeroableOption`, and `Wrapper<T>`. Helper types include `ChainPinInit` and `ChainInit`.

## Control Flow
Initializers write into caller-provided uninitialized slots. `PinInit::__pinned_init` promises a fully initialized pinned value on success or cleaned uninitialized memory on error. `Init::__init` has the same cleanup contract but permits later moves. Chaining wrappers run an initializer, call a user closure, and drop the initialized value if the closure fails. Array helpers initialize elements one by one and drop the initialized prefix on error. Scope helpers create an initializer after running a fallible closure. Zeroing helpers write bytes or return zeroed values for `T: Zeroable`.

## Dependencies
The crate is `no_std` unless `std` is enabled, optionally uses `alloc`, re-exports proc macros from `pin_init_internal`, and relies on core pinning, pointer, cell, numeric, and memory APIs.

## Integration Points
Kernel Rust code and standalone users use this crate to initialize self-referential, C-backed, or large values without intermediate moves. The proc macros expand into `__internal` items from this crate.

## Risks
The unsafe trait contracts are central: manual implementers must completely initialize or completely clean up. `Zeroable` is unsafe because all-zero bit patterns are not valid for every type. Stack and heap helpers must preserve pinning and avoid dropping uninitialized memory. Feature gates affect API availability.

## Test/Build Signals
Doctests and examples cover macro syntax, stack initialization, heap initialization, chaining, arrays, zeroing, and pinned drop. Compile-fail coverage is important for unsafe contract enforcement.
