# Research: sources/gcc/libgrust/rustc-lib/core/src/marker.rs

## Purpose
`marker.rs` defines core marker traits, lang items, and zero-sized marker types that the compiler uses to model type properties instead of runtime behavior. It is the central home for `Send`, `Sync`, `Sized`, `Copy`, `Unpin`, `PhantomData`, `PhantomPinned`, structural-match markers, and internal `Freeze`/`DiscriminantKind` plumbing.

## Important APIs/Data Structures
- `unsafe auto trait Send` and `unsafe auto trait Sync`: compiler-driven thread-safety markers, with explicit negative impls for raw pointers.
- `trait Sized` and `trait Unsize<T: ?Sized>`: language-level sizing and DST coercion hooks.
- `trait StructuralPartialEq` and `trait StructuralEq`: derive-driven markers for constant pattern matching.
- `trait Copy: Clone`: bitwise-copy marker, plus builtin derive macro `Copy`.
- `struct PhantomData<T: ?Sized>`: zero-sized ownership/lifetime/type marker with custom `Hash`, `Eq`, `Ord`, `Copy`, `Clone`, and `Default` impls.
- `trait DiscriminantKind`: compiler-internal associated-type hook used by `core::mem::Discriminant`.
- `unsafe auto trait Freeze`: internal marker for “contains no direct `UnsafeCell`”.
- `auto trait Unpin` and `struct PhantomPinned`: pinning opt-in/opt-out mechanism.

## Control Flow
This file is mostly declarative. The main “flow” is in trait resolution:
- The compiler auto-implements `Send`, `Sync`, `Freeze`, and `Unpin` unless blocked by explicit negative impls or field composition.
- `PhantomData<T>` uses the `impls!` macro to provide trivial trait behavior that ignores `T` at runtime.
- `copy_impls` enumerates primitive and pointer/reference `Copy` impls that the compiler and standard library rely on.
- `PhantomPinned` uses `impl !Unpin` to force pin-sensitivity when embedded in another type.

## Dependencies
- `crate::cell::UnsafeCell` for the negative `Freeze` impl.
- `crate::cmp`, `crate::fmt::Debug`, `crate::hash::{Hash, Hasher}` for `PhantomData` and `DiscriminantKind` bounds.
- Compiler lang items and `rustc_*` attributes are integral to this file’s behavior.

## Integration Points
- `core::mem` depends on `DiscriminantKind` for `Discriminant<T>` and `mem::discriminant`.
- `core::pin` and pin-aware APIs depend on `Unpin` and `PhantomPinned`.
- Auto trait resolution across the entire language depends on `Send`, `Sync`, `Freeze`, and `Unpin`.
- Unsafe abstractions use `PhantomData` to express ownership, variance, and drop-check behavior without storing values.

## Risks
- `PhantomData<T>` semantically signals ownership/lifetime relationships; choosing `PhantomData<T>` versus `PhantomData<&'a T>` versus raw-pointer forms changes drop-check and variance behavior.
- `Send`/`Sync` are unsafe contracts. Incorrect manual impls elsewhere can create data races or aliasing UB.
- `Freeze` and `DiscriminantKind` are compiler-internal and not designed as stable extension points.
- `Copy` is public API surface: adding or removing it changes move semantics and can be breaking.

## Test/Build Signals
- `#[cfg_attr(not(test), rustc_diagnostic_item = ...)]` shows compiler integration differs between test and non-test builds.
- The file relies heavily on rustc lang items such as `sized`, `copy`, `sync`, `phantom_data`, `freeze`, and `unpin`.
- Documentation includes `compile_fail` examples for phantom lifetime misuse.
- There are no local unit tests here; validation is primarily through compiler behavior, doc tests, and broader trait-resolution tests.
