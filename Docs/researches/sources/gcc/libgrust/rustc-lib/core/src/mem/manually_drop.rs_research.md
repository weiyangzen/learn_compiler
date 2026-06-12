# Research: sources/gcc/libgrust/rustc-lib/core/src/mem/manually_drop.rs

## Purpose
`manually_drop.rs` defines `ManuallyDrop<T>`, a transparent wrapper that suppresses Rust’s automatic destructor execution while preserving `T`’s layout. It is the low-level “I will handle drop semantics myself” primitive used by other unsafe memory abstractions.

## Important APIs/Data Structures
- `#[repr(transparent)] pub struct ManuallyDrop<T: ?Sized> { value: T }`
- `const fn new(value: T) -> ManuallyDrop<T>`: wrap a value without changing layout.
- `const fn into_inner(slot: ManuallyDrop<T>) -> T`: recover ownership so normal drop semantics resume.
- `unsafe fn take(slot: &mut ManuallyDrop<T>) -> T`: copy/move out with `ptr::read`, leaving the wrapper unchanged.
- `unsafe fn drop(slot: &mut ManuallyDrop<T>)`: run `T`’s destructor in place with `ptr::drop_in_place`.
- `Deref`/`DerefMut`: safe access to the wrapped value.

## Control Flow
- Construction is trivial: `new` stores `value`.
- `into_inner` consumes the wrapper and returns `T`.
- `take` performs a raw read from `&mut value`; this duplicates bits and therefore requires the caller to prevent future use.
- `drop` invokes the destructor in place but leaves the memory contents conceptually unchanged from the compiler’s perspective, creating the documented “zombie value” hazard.

## Dependencies
- `crate::ops::{Deref, DerefMut}` for ergonomic access.
- `crate::ptr` for `read` and `drop_in_place`.

## Integration Points
- Re-exported by `core::mem`.
- Used by `MaybeUninit<T>` as the initialized union arm so `MaybeUninit` can hold initialized values without implicit drop.
- Commonly used by unsafe containers, FFI handoff code, and custom drop-order logic.

## Risks
- Safe deref means a dropped `ManuallyDrop<T>` must never be exposed as initialized safe data again.
- `take` can duplicate ownership of non-`Copy` data if the wrapper is reused.
- `drop` can be called twice unless the caller enforces single-destruction discipline.
- The docs explicitly discourage using it for drop-order control unless the code also handles unwinding correctly.

## Test/Build Signals
- Stable surface with `#[lang = "manually_drop"]`.
- `new` and `into_inner` are const-stable.
- The file mostly relies on documentation examples rather than local tests.
- Trait derives (`Copy`, `Clone`, `Debug`, `Default`, ordering/hash traits) show it is intended to be layout-only, not behavior-heavy.
