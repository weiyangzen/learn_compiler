# Research: sources/gcc/libgrust/rustc-lib/core/src/convert/mod.rs

## Purpose
This module defines `core`'s conversion trait surface: `AsRef`, `AsMut`, `Into`, `From`, `TryInto`, `TryFrom`, the `identity` helper, and the uninhabited `Infallible` error type. It also re-exports `FloatToInt` from the sibling `num` module, making `convert` the public entry point for both infallible and fallible conversion contracts.

## Important APIs/data structures
- `pub const fn identity<T>(x: T) -> T`: returns its argument unchanged and is used as a first-class function.
- Traits: `AsRef<T>`, `AsMut<T>`, `Into<T>`, `From<T>`, `TryInto<T>`, `TryFrom<T>`.
- Blanket impls:
  - `Into<U> for T where U: From<T>`
  - `From<T> for T`
  - `TryInto<U> for T where U: TryFrom<T>`
  - `TryFrom<U> for T where U: Into<T>, Error = Infallible`
- Concrete impls for borrowed slice/string forwarding, plus `AsMut<U> for &mut T where T: AsMut<U>`.
- `pub enum Infallible {}` with `Clone`, `Debug`, `Display`, ordering, `Hash`, and `From<!>` impls.
- Reservation impl `impl<T> From<!> for T` preserves future never-type coherence.

## Control flow
The module is mostly declarative. Runtime behavior is limited to direct forwarding:
- `identity` returns immediately.
- Blanket conversion impls route calls to `U::from`, `U::try_from`, or `U::into`.
- `Infallible` trait impls use `match *self {}` to express unreachable execution.
- `mod num;` and `pub use num::FloatToInt;` delegate float-to-int specifics to the sibling file.

## Dependencies
- Uses `crate::fmt` for `Infallible` formatting.
- Uses `crate::hash::{Hash, Hasher}` for `Infallible` hashing.
- Depends on `convert/num.rs` for `FloatToInt`.
- References the never type `!` and core comparison traits through fully qualified paths.

## Integration points
- This is a foundational API consumed across `core`, `alloc`, and `std`.
- `TryFrom`/`TryInto` interoperate with `TryFromIntError` and primitive conversion impls defined in `convert/num.rs`.
- Formatting and hashing support for `Infallible` let generic `Result<T, E>` APIs work cleanly with debug/logging and map/set usage.
- The `identity` helper is designed for iterator/function-combinator call sites.

## Risks
- The `From<!> for T` reservation impl is a coherence safeguard; changing it incorrectly would break future never-type evolution.
- `AsRef`/`AsMut` are documented as infallible; code relying on them for validation would violate the module’s contract.
- The blanket `TryFrom<U> for T where U: Into<T>` can surprise readers because apparently fallible APIs become infallible with `Infallible` errors.
- `Infallible`’s future aliasing to `!` is explicitly called out as a compatibility risk for overlapping impls.

## Test/build signals
- Extensive stability annotations (`rust1`, `try_from`, `convert_infallible`, etc.) show long-lived standard-library API commitments.
- The file is heavily documented with examples, indicating doctest coverage expectations.
- The built-in derive macro export for `Default` is absent here, but the built-in style and `rustc_reservation_impl` attribute signal compiler integration rather than ordinary library-only behavior.
