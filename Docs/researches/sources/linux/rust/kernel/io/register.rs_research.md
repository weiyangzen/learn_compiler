# Research: sources/linux/rust/kernel/io/register.rs

## Purpose
This file defines the typed register system used with `kernel::io::Io`. Its `register!` macro generates transparent register value types, bitfield accessors, offset/location metadata, array indexing helpers, and debug output.

## Important APIs and Data Structures
- `pub trait Register` declares backing `Storage` and base `OFFSET`.
- `FixedRegister`, `RelativeRegister`, `RegisterArray`, and `RelativeRegisterArray` classify location forms.
- `FixedRegisterLoc`, `RelativeRegisterLoc`, `RegisterArrayLoc`, and `RelativeRegisterArrayLoc` implement `IoLoc`.
- `RegisterBase<T>` supplies const base addresses for relative registers.
- `WithBase` and `Array` provide `of::<Base>()`, `at(idx)`, and `try_at(idx)` helpers.
- `LocatedRegister` lets `Io::write_reg` accept values that carry or imply a location.
- `register!` supports fixed registers, aliases, relative registers, fixed arrays, relative arrays, explicit strides, and field conversions with raw, `=>`, or `?=>` syntax.

## Control Flow
The macro dispatches each declaration to a private rule based on address form. It emits a transparent value struct, conversion to/from storage, `Zeroable`, `Register` metadata, and the appropriate location traits. For each field it creates masks, shifts, private bounded extraction/insertion helpers, public getters/setters, optional const setters, fallible range setters, and a `Debug` implementation that prints raw and field values. Array location constructors validate constant indices with `build_assert!` and runtime indices with `Option`.

## Dependencies
The file depends on `crate::io::IoLoc`, `kernel::num::Bounded`, `TryIntoBounded`, `kernel::fmt`, `kernel::macros::paste`, `build_assert`, `static_assert`, and `pin_init::Zeroable`. It integrates with `io.rs` by implementing `IoLoc` for generated locations and register values.

## Integration Points
Hardware drivers define registers with `register!` and then call `io.read(REG)`, `io.write(REG, value)`, `io.write_reg(value)`, or `io.update(REG, ...)`. Relative register support lets one layout be reused for repeated hardware blocks. Array support gives checked register-bank indexing.

## Risks
Macro-generated masks use shifts based on literal field bounds; invalid field ranges may produce compile-time failures or nonsensical masks. Constant-index `at` relies on compile-time known inputs for `build_assert!`; dynamic callers must use `try_at`. `LocatedRegister` for fixed registers may be surprising because the value's type carries the write location. Debug formatting calls all field getters, including fallible converted fields when generated that way, so conversion behavior must be reviewable.

## Test/Build Signals
Extensive documentation examples cover fixed, relative, array, relative array, alias, and field access usage. Build-time assertions check array bounds, stride at least storage size, and constant field value ranges through `Bounded`.
