# Research: sources/linux/rust/kernel/alloc/kbox.rs

## Purpose
This module implements the kernel Rust `Box` type: a fallible, allocator-parameterized owning heap pointer for single values and slices. It provides `KBox`, `VBox`, and `KVBox` aliases for the concrete kernel allocators.

## Important APIs/Data Structures
`Box<T, A>` is a transparent wrapper over `NonNull<T>` plus allocator marker `PhantomData<A>`, with `CoercePointee` support for unsized coercions. Aliases are `KBox<T>`, `VBox<T>`, and `KVBox<T>`. Constructors and conversions include `new()`, `new_uninit()`, `pin()`, `pin_slice()`, `from_raw()`, `into_raw()`, `leak()`, `assume_init()`, `write()`, `drop_contents()`, `into_inner()`, and `into_pin()`. It implements `ZeroableOption`, `Send`, `Sync`, `InPlaceWrite`, `InPlaceInit`, `ForeignOwnable`, `Deref`, `DerefMut`, `Borrow`, `BorrowMut`, `Display`, `Debug`, `Drop`, and `AsPageIter` for `VBox<T>`.

## Control Flow
Allocation starts with a `Layout` for `MaybeUninit<T>` and calls `A::alloc()` with explicit GFP flags. Initialization writes into the allocated slot and then converts from `Box<MaybeUninit<T>, A>` to `Box<T, A>`. Pinning wraps the box without moving the allocation. `pin_slice()` allocates a vector with capacity, initializes each element in place with `PinInit`, increments initialized length, then converts raw parts into a boxed slice. `Drop` drops the contained value and frees the allocation through `A::free()` using `Layout::for_value()`.

## Dependencies
It depends on the allocator module, `AllocError`, `Flags`, `NumaNode`, `core` pointer/layout/pin/borrow traits, `crate::ffi::c_void`, `crate::fmt`, `crate::init::InPlaceInit`, `crate::page::AsPageIter`, `crate::types::ForeignOwnable`, and `pin_init` traits.

## Integration Points
This is the central owned heap primitive for Rust kernel abstractions. It interoperates with C ownership through `ForeignOwnable`, with in-place/pinned initialization macros through `pin_init`, with page iteration for vmalloc allocations, and with container code such as `Vec` during boxed-slice construction.

## Risks
The module has many unsafe boundaries: raw pointer reconstruction must use the same allocator, `assume_init()` requires full initialization, `ForeignOwnable` requires correct lifetime and ownership transfer, and `Drop` must use the exact layout originally allocated. `into_raw()` and `leak()` intentionally bypass automatic freeing. `pin_slice()` must correctly drop already initialized elements on failure through the vector path. `AsPageIter` for `VBox<T>` assumes the box allocation is vmalloc-backed.

## Test/Build Signals
Signals include successful doctest/rustdoc examples for KBox/VBox/KVBox, allocator KUnit coverage, and compile-time trait checks for pin initialization and foreign ownership. Runtime checks should exercise allocation failure, zero-sized types, raw pointer round-trips, pinned initialization failure cleanup, and vmalloc page iteration.
