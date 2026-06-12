# Research: sources/linux/rust/pin-init/src/__internal.rs

## Purpose
This file contains runtime internals used by the public pin-init crate and its proc macros. It defines unsafe tokens, marker traits, closure wrappers, stack storage, drop guards, and a failing initializer.

## Important APIs/Data Structures
`Invariant<T>` provides invariant phantom typing. `InitClosure` implements `Init` and `PinInit` for unsafe closure-based initializers. `InitOk` is a macro-only success token. `HasPinData`, `PinData`, `HasInitData`, and `InitData` support macro-generated type inference and field projection. `StackInit<T>` manages stack-pinned storage. `DropGuard<T>` owns a partially initialized field. `OnlyCallFromDrop` gates pinned destruction. `AlwaysFail<T>` supports `assert_pinned!`.

## Control Flow
`InitClosure` forwards initialization to its stored closure. `StackInit::init` drops any previous initialized value, runs a `PinInit` into its `MaybeUninit<T>`, marks it initialized, and returns `Pin<&mut T>`. `DropGuard` drops its pointee unless forgotten. `AlwaysFail` always returns `Err(())`.

## Dependencies
It imports the public crate prelude via `super::*` and uses `MaybeUninit`, `Pin`, `PhantomData`, `ptr`, and `Result`.

## Integration Points
Proc macro expansions from `init.rs`, `pin_data.rs`, and `pinned_drop.rs` reference these internals directly. Public macros `stack_pin_init!`, `stack_try_pin_init!`, and `assert_pinned!` also use them.

## Risks
These items are safety-critical and intentionally not stable user APIs. `InitOk` and `OnlyCallFromDrop` rely on unsafe constructors being called only by generated code. `StackInit` must not move initialized pinned values and must correctly drop on reuse.

## Test/Build Signals
The `stack_init_reuse` test under `feature = "std"` validates reusing stack storage drops the previous value. Compile tests around proc macro expansion validate the internal trait contracts.
