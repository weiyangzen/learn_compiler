# Research: sources/linux/rust/kernel/firmware.rs

## Purpose
This file wraps the kernel firmware loader in Rust. It provides an owned `Firmware` handle with slice access to the loaded blob and a const-time builder/macro for emitting flexible `MODULE_FIRMWARE` `.modinfo` entries.

## Important APIs and Data Structures
- `struct FwFunc` wraps supported firmware request functions and is used to share request logic.
- `pub struct Firmware(NonNull<bindings::firmware>)` owns a `struct firmware`.
- `Firmware::request` and `Firmware::request_nowarn` call the normal and no-warning firmware request variants.
- `Firmware::size` and `Firmware::data` expose blob size and immutable bytes.
- `Drop` calls `release_firmware`.
- `module_firmware!(Builder)` emits a static byte array in `.modinfo`.
- `pub struct ModInfoBuilder<const N: usize>` builds NUL-separated `firmware=` strings in const context.
- `ModInfoBuilder::new_entry`, `push`, `build_length`, and `build` form the two-pass length/build pattern.

## Control Flow
Runtime requests flow through `request_internal`: initialize a null firmware pointer, invoke the selected C request function, return `Error::from_errno` on nonzero return, then wrap the non-null result. Accessors read `size` and construct a slice over `data`. The macro path computes a module prefix, calls `Builder::create(...).build_length()` to size a static, and calls `build()` to populate it.

## Dependencies
The file depends on `bindings` firmware APIs, `Device`, `CStr`, `CStrExt`, `Error`, `Result`, and module metadata traits/macros. Const builder logic depends on `crate::build_error!` for misuse such as pushing before `new_entry` or mismatched final length.

## Integration Points
Drivers call `Firmware::request*` during probe or setup and can parse the returned byte slice. Module declarations use `module_firmware!` when firmware names must be generated rather than listed directly in the base module metadata. The C module loader consumes the emitted `.modinfo` entries.

## Risks
The firmware pointer invariant depends on C returning a valid pointer on success. `data()` trusts the C firmware size/data pair; corrupted C state would produce invalid slices. `ModInfoBuilder` has a non-obvious zero-size first pass and fixed-size second pass; builder authors must call `new_entry` before `push`, and all generated strings must fit the computed length exactly.

## Test/Build Signals
Doctests demonstrate firmware request and `module_firmware!` usage. Compile-time builder checks are strong: invalid push ordering or length mismatches trigger build errors. Runtime build signals include successful bindings to `request_firmware`, `firmware_request_nowarn`, and `release_firmware`.
