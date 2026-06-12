# Research: sources/linux/drivers/gpu/nova-core/num.rs

## Purpose

This file provides temporary numeric conversion helpers for Nova until equivalent support can live in the kernel crate. It replaces unchecked `as` casts with lossless, architecture-aware conversion traits and compile-time constant conversion macros.

## Important APIs/Data Structures

- `impl_safe_as!` generates const functions such as `u32_as_usize()` and `usize_as_u64()` for guaranteed widening or same-width conversions.
- `FromSafeCast<T>` provides infallible non-const lossless conversion into `Self`.
- `IntoSafeCast<T>` mirrors standard `Into` for types with `FromSafeCast` implementations.
- `impl_const_into!` generates const generic functions for checked narrowing of constant values.
- `bounded_enum!` generates enums tied to `kernel::num::Bounded` values with `From` or `TryFrom` conversions.

## Control Flow

- Most logic is compile-time macro expansion.
- Safe casts use `static_assert!` to ensure destination width is at least source width for the current target.
- Constant narrowing uses `build_assert!` to reject constants outside the destination range.
- `bounded_enum!` maps bounded integer values through a `match`, either returning `EINVAL` for unknown values or requiring exhaustive coverage.

## Dependencies

- `kernel::macros::paste` builds function names from type names.
- Kernel `static_assert!` and `build_assert!` enforce compile-time guarantees.
- `kernel::num::Bounded` is the bounded integer type integrated by `bounded_enum!`.

## Integration Points

- Nova register and firmware code uses `FromSafeCast` to convert register fields and offsets without unchecked truncation.
- Const helpers are suitable for register constants, size calculations, and compile-time layouts.
- `bounded_enum!` supports typed register fields generated or wrapped by the bitfield/register code.

## Risks

- The implemented conversion matrix is intentionally narrow; missing combinations may tempt future callers back to raw `as`.
- `cfg(CONFIG_32BIT)` and `cfg(CONFIG_64BIT)` assumptions must match supported kernel architectures.
- `bounded_enum!`'s exhaustive `From` mode depends on all bounded values being represented by variants; incomplete enums become compile-time or unreachable-code hazards.

## Test/Build Signals

- Compile-time assertions are the main safety signal and should fail on unsupported lossy conversions.
- Rust doctests are illustrative but likely not run in kernel builds.
- Build failures in users such as `regs.rs`, `sequencer.rs`, and `vbios.rs` reveal missing or invalid conversion paths.
