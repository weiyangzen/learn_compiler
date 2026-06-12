# Research: sources/linux/rust/pin-init/examples/big_struct_in_place.rs

## Purpose
This example demonstrates why in-place initialization matters: it constructs a `BigStruct` larger than 1 GiB without first materializing it on the stack.

## Important APIs/Data Structures
`BigStruct` contains a 1 GiB byte array, scalar fields, and a nested `ManagedBuf`. `ManagedBuf::new` returns `impl Init<Self>` using `init!` and `init_zeroed`. The example uses `Box::init` from `InPlaceInit`.

## Control Flow
`main` runs only when `std` or `alloc` is enabled. It calls `Box::init(init!(BigStruct { ... }))`, zero-initializes both large buffers in place, writes scalar fields directly, unwraps allocation/init success, and prints the final object size.

## Dependencies
The file depends on `pin_init::*`, the `alloc` or `std` smart-pointer support in the pin-init crate, and compiler feature cfgs for lint reasons and raw reference operations.

## Integration Points
It serves as a runnable demonstration for `pin-init/src/lib.rs` APIs: `init!`, `init_zeroed`, `Init`, `InPlaceInit`, and `Box::init`.

## Risks
The example allocates more than 1 GiB, so it can fail or be unsuitable for constrained test environments. It intentionally relies on heap allocation being available. The `.unwrap()` is acceptable for an example but not production error handling.

## Test/Build Signals
Compilation validates `Init` macro expansion for nested in-place fields. Runtime success prints the size of `BigStruct`; allocation failure panics at `unwrap`.
