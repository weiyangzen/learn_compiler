# Research: sources/linux/drivers/gpu/nova-core/bitfield.rs

## Purpose
This file defines the `bitfield!` macro used to generate transparent register/field wrapper types with typed getters, builder-style setters, `Debug`, and `Default` implementations.

## Important APIs and Data Structures
The main API is `bitfield! { pub struct Name(u32) { hi:lo field as type ...; } }`. It supports raw casts, infallible conversion with `=>`, and fallible conversion with `?=>`. Generated types implement `From<Name> for storage`, `Debug`, `Default`, per-field constants for mask/shift/range, getters, and `set_*` methods. The macro uses `kernel::bits::genmask_*`, `kernel::build_assert!`, and `kernel::macros::paste!`.

## Control Flow
Macro expansion first emits the wrapper type, then dispatches parsed fields to accessor generation, debug formatting, and default initialization. Compile-time checks ensure boolean fields cover exactly one bit and other fields have `hi >= lo`. Accessors mask and shift storage values before applying the requested conversion; setters convert the typed value back into the storage type, shift, mask, and merge it into the raw value.

## Dependencies
The macro depends on kernel Rust helpers for paste, bitmask generation, formatting, and build-time assertions. It is intended to support register definitions and other packed hardware structures in Nova Core.

## Integration Points
Generated bitfields are used by register wrappers and firmware/GSP protocol structures that need readable field access without hand-written masks. `Default` calls every setter with the target type's default, which means converted enum-like fields must provide a meaningful `Default`.

## Risks
Setter conversions require `From` chains to exist in both directions implied by the field declaration. Incorrect field ranges compile into incorrect hardware programming. The macro supports storage sizes 1, 2, 4, and 8 bytes only; other storage types cause a build error. Fallible getters expose invalid hardware values as `Result`, but callers must check them.

## Test/Build Signals
Build-time expansion is the main signal; bad ranges or unsupported storage sizes fail compilation. Runtime or unit-style coverage should exercise getter/setter round trips, default values, boolean bounds, fallible enum conversion, and `Debug` output for representative register wrappers.
